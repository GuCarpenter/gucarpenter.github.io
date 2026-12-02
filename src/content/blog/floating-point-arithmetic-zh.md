---
title: "浮点数的运算"
description: "IEEE 754 强制规定的六种运算（加减乘除、FMA、开方）的契约与精确性结论，以及 CUDA SFU 与 Tensor Core 的近似实现和误差界。"
pubDate: 2026-12-02
tags:
  - floating-point
  - computer-architecture
  - numerical-analysis
  - cuda
lang: "zh"
---

IEEE-754除了规定[浮点数的表示](https://gucarpenter.github.io/zh/blog/floating-point-representation/)，[浮点数的舍入和转换](https://gucarpenter.github.io/zh/blog/floating-point-rounding-and-conversion/)，同时也规定了浮点数的运算。但标准只对6种运算做了强制规定，更多的运算只是推荐规定[^754-ops]，在实际中出于性能考虑往往不会遵循[^cuda-dev]。

## 运算契约

IEEE-754规定的浮点数运算规则也是理想中的浮点数运算规则：先按无限精度算出精确结果，再按当前舍入方向属性把它压进目标格式。

根据这条规则带来了遵循IEEE-754浮点数运算的三条性质：

1. **结果唯一。** 同一格式、同一输入、同一舍入模式，结果与实现无关。这意味着跨厂商、跨编译器比对数值成为可能。
2. **单调。** 固定一个操作数时，加法、乘法（同号）、开方对另一个操作数单调。
3. **相对误差界。** 在范围之内走默认舍入 $fl(x\circ y)=(x\circ y)(1+\delta)$，$|\delta|\le u$。

对于整数运算中恒成立的交换律、结合律和分配律，只有交换律还成立，其他两者都不成立。

以加法的结合律为例，bf16下$t=8$，取$a=2^{t+1}=512$、$b=-2^{t+1}=-512$、$c=1$：$b+c$ 落进低一档 binade（那里 $\operatorname{ulp}=2$），与 $b$ 的距离正好是半个 $\operatorname{ulp}$，取偶把它舍回 $b$；而 $a+b$ 精确为零，再加上 $c$ 就留下 1:

$$
RN\big(a+RN(b+c)\big)=0,\qquad RN\big(RN(a+b)+c\big)=1 ,
$$

相反，对于乘法的结合律而言，如果不存在溢出，其相对误差有界[^hb-props]。

对于 $P_1=RN(RN(a\times b)\times c)$ 与 $P_2=RN(a\times RN(b\times c))$ 满足：

$$
\frac{P_1}{P_2}=1+\epsilon,\qquad |\epsilon|\le \frac{(1+u)^2}{(1-u)^2} - 1 = \frac{4u}{(1-u)^2}
$$

## 强制规定的6种运算

### 加法和减法

浮点数中的减法和加法是同构的，只需要翻转第二个操作数的符号位就可以从减法变成加法。

加减法和其他操作不同的是实现时需要先对尾数移位来对齐指数，最后再做舍入。因此会看到大数吃小数的情况，比如上面的bf16结合律的例子。

减法有一个比较有意思的性质，相近的两数相减不存在舍入误差，称为**Sterbenz 引理**：同号且 $y/2\le x\le 2y$ 时，$x-y$ 没有舍入误差[^sterbenz]。证明如下：

不妨设 $x\ge y$（差值与顺序无关），条件于是写成 $y\le x\le 2y$，并取 $x=m_x2^{E_x-n}$、$y=m_y2^{E_y-n}$，其中 $m_x,m_y\in[2^n,2^{n+1})$ 是整数。记 $g=2^{E_y-n}$：$x\ge y$ 已保证 $E_y\le E_x$，这是两者中更细的格点，两个操作数都是它的整数倍。

$x\le 2y<2^{E_y+2}$ 给出 $E_x\le E_y+1$，所以 $k=E_x-E_y\in\{0,1\}$，差值以 $g$ 计是 $(m_x2^{k}-m_y)g$。

位数由 $x\le 2y$ 直接绑住：它给出 $m_x\le m_y$，$k=1$ 时于是有 $0<2m_x-m_y\le m_y$，$k=0$ 时 $|m_x-m_y|<2^n\le m_y$。两种情形合起来是

$$
|m_x2^{k}-m_y|\le m_y<2^{n+1}=2^{t},
$$

即差值用 $t$ 位尾数必然表示得下，故 $RN(x-y)=x-y$。这一步假设非规格化数可用：$|x-y|$ 可以小于 $2^{E_{\min}}$，此时靠非规格化区保住那几位[^sterbenz]。

普通的加法会丢信息，但基于Sterbenz引理，我们可以找出丢失的那部分信息$e$。假设$|x|\ge|y|$，

$$
s=x+y,\qquad z=s-x,\qquad e=y-z
$$

给出 $s=RN(x+y)$ 且 $x+y=s+e$，即和可以精确表示为两个浮点数[^hb-exact]。前提是最近舍入与$|x|\ge|y|$ ——这个大小关系保证 $s-x$ 与 $y-t$ 两次减法都落在 Sterbenz 区间里，因而精确。这条定理是补偿求和的基础。

加减法还有另外一个性质：如果 $RN(x+y)$ 落进非规格化区，加法没有舍入误差——两个操作数都是最小非规格化数的整数倍[^hb-exact]。

### 乘法

乘法的精确结果需要 $2t$ 位尾数，然后通过舍入压回 $n$ 位。

乘积在更宽的格式里常常精确。 fp16 乘 fp16 需要 $2\times11=22$ 位有效位，bf16 乘 bf16 需要 $16$ 位，两者都落在 fp32 的 24 位以内。所以往往用fp32作为累加器。

### 融合乘加

融合乘加（FMA）在体系结构中是非常重要的算子，它把 $x\cdot y+z$ 当作一次运算：精确乘积、精确加法、只舍入一次，既提升了性能又减少了舍入误差。以下是一个fp32例子对误差的影响。

取 $x=y=1+2^{-22}$、$z=-(1+2^{-21})$：乘积的精确值是 $1+2^{-21}+2^{-44}$，中间结果给 `3f800004`；融合路径一路算完再舍入，给 `29800000`，即 $2^{-44}$；先乘后加在那一步就把 $2^{-44}$ 舍掉，随后与 $z$ 相消，得 `00000000`。

两个 FMA 可以用来计算一个精确乘积。*令 $p=RN(xy)$、$e=\mathrm{fma}(x,y,-p)$，则 $e$ 是 $xy-p$ 的精确值，于是 $xy=p+e$ 精确成立[^hb-exact]。证明与 Sterbenz 同一骨架：先找公共格点，再数倍数要几位。

取 $x=m_x2^{E_x-n}$、$y=m_y2^{E_y-n}$、$p=m_p2^{E_p-n}$，$m_x,m_y,m_p$ 都是整数。精确积是 $m_xm_y2^{E_x+E_y-2n}$，格点间距 $2^{E_x+E_y-2n}$，比 $p$ 所在的 $2^{E_p-n}$ 细；误差 $\delta=xy-p$ 因此是细格点的整数倍，且 $|\delta|\le\tfrac12\operatorname{ulp}(p)=2^{E_p-n-1}$。

位数这一步和 Sterbenz 不同源。$m_x,m_y<2^{n+1}$ 给出 $xy\in[2^{E_x+E_y},2^{E_x+E_y+2})$。要进位到上边界 $2^{E_x+E_y+2}$，$xy$ 得落进距它半个 $\operatorname{ulp}=2^{E_x+E_y-n}$ 以内的窄条；而乘积最大取 $(2^{n+1}-1)^2\,2^{E_x+E_y-2n}$，离边界 $(2^{n+2}-1)2^{E_x+E_y-2n}\approx4\cdot2^{E_x+E_y-n}$，比窄条宽得多，所以 $p$ 留在边界之下，$E_p-E_x-E_y\in\{0,1\}$。以细格点计，$\delta$ 的倍数不超过

$$
\frac{2^{E_p-n-1}}{2^{E_x+E_y-2n}}=2^{\,E_p-E_x-E_y+n-1}\le 2^{n}=2^{t-1},
$$

即 $\delta$ 用 $t$ 位尾数表示得下，$\mathrm{fma}(x,y,-p)=RN(\delta)=\delta$，两段拼起来 $xy=p+\delta$ 精确。位数也对得上：$p$ 与 $\delta$ 各 $t$ 位，合计 $2t$，正是精确积需要的宽度——这一步就是把 $2t$ 位切成两个 $t$ 位。

实际上在GPU的实现中，加减法、乘法都会归一成FMA进行计算，cuda编译器默认开启 `-fmad=true`，即走FMA路径[^cuda-intr]。

### 除法

除法的精确结果可能没有有限位表示比如$1/3$，符合IEEE规范要求的"一次舍入"需要额外判定步骤，判据是余数，尾数位本身给不出答案。正确舍入的除法实现性能较差，因此一般还会有近似实现。比如在cuda中存在`__fdiv_rn` 遵循IEEE舍入的函数和`__fdividef`近似计算的函数，后者只能保证误差在2ulp 之内。此外`/`会根据编译开关`-prec-div=`选择不同的函数，默认走IEEE舍入[^cuda-intr]。

### 开方

$\sqrt{x}$ 是强制档里唯一的单目数值运算，它的值域性质在所有运算中独一无二：**既不上溢也不下溢**。推导只有三行[^hb-sqrt]。正数的最小可能值是最小非规格化数 $2^{E_{\min}-n}$，开方后不小于 $2^{(E_{\min}-n)/2}$；754 的二进制格式都满足 $t=n+1\le1-E_{\min}$，即 $n\le-E_{\min}$，于是 $(E_{\min}-n)/2\ge E_{\min}$，得到下界

$$
\sqrt{x}\ \ge\ 2^{(E_{\min}-n)/2}\ \ge\ 2^{E_{\min}} .
$$

上界一侧，$x<2^{E_{\max}+1}$ 给出 $\sqrt{x}<2^{(E_{\max}+1)/2}\le2^{E_{\max}}$。两端都落在规格化范围内，上溢与下溢都不会发生。

和除法一样，开方也有正确舍入与近似两档实现，靠 `-prec-sqrt=` 切换。默认 `-prec-sqrt=true` 时 `sqrtf` 走 `__fsqrt_rn` ，遵循IEEE规范；`-prec-sqrt=false` 时它退化为一条 `MUFU.SQRT`，最大误差1 ulp[^cuda-sqrt]。

## 非强制规定的计算

除了上面强制规定的6种运算，IEEE还有大量推荐规定的运算[^hb-elem]。但实际一般都走的近似实现，只承诺误差范围在若干ulp以内。

### CUDA的SFU指令

CUDA 的SFU原生支持8种指令（SASS 里的 `MUFU`），每个对应一个数学函数。下表是**裸指令**的误差：

| 函数           | 操作码         | 误差范围                                                                     |
| ------------ | ----------- | ------------------------------------------------------------------------ |
| $1/x$        | `MUFU.RCP`  | $\le1$ ulp，全范围                                                           |
| $1/\sqrt{x}$ | `MUFU.RSQ`  | 相对误差 $\le2^{-22.9}$，全正范围                                                 |
| $\sqrt{x}$   | `MUFU.SQRT` | 相对误差 $\le2^{-23}$，全正范围                                                   |
| $2^x$        | `MUFU.EX2`  | $\le2$ ulp，全范围                                                           |
| $\log_2x$    | `MUFU.LG2`  | $(0.5,2)$ 内绝对误差 $\le2^{-22}$；区间外相对误差 $\le2^{-22}$，折合 $2\text{–}4$ ulp    |
| $\sin x$     | `MUFU.SIN`  | 绝对误差 $\le2^{-20.5}$（$[-2\pi,2\pi]$）；$[-100\pi,100\pi]$ 上界放宽到 $2^{-14.7}$ |
| $\cos x$     | `MUFU.COS`  | 绝对误差 $\le2^{-20.4}$（$[-2\pi,2\pi]$）；$[-100\pi,100\pi]$ 上界放宽到 $2^{-14.7}$ |
| $\tanh x$    | `MUFU.TANH` | **实测** 相对误差 $\le2^{-16.5}$，文档写 $2^{-11}$，松约 $50$ 倍                       |

表按 PTX ISA 9.5 §9.7 各指令 Notes 抄录[^ptx-approx]。`MUFU.TANH` 实测与文档差大约50倍。

从这里可以看到三种误差的表示方式，对于值接近0的函数，用绝对误差来表示（如果还记得非规格化数相对误差失效的结论）。其他情况则倾向于使用相对误差或ulp。

其实现主要通过分段查表和二次插值完成[^sfu-oberman]。

###  Tensor Core指令

CUDA的Tensor Core相当于FMA的扩展，对$K$对值一次性进行点积计算。以下是它的计算模型。

fp32 混合精度路径走的是**融合点积加**（FDPA）：$K$ 对乘积与累加器一次对齐、一次截断、一次舍入。三个参数 $(L,F,\rho)$ 决定全部行为[^tc-model]：

$$
\begin{aligned}
&\text{输入}\quad a_0,\dots,a_{L-1},\ b_0,\dots,b_{L-1},\ c\\
&\text{参数}\quad L,\ F,\ \rho \qquad \text{输出}\quad d
\end{aligned}
$$

$$
\begin{aligned}
&\text{① 精确乘积}\quad && s_k=\operatorname{Sig}(a_k)\operatorname{Sig}(b_k),\quad e_k=\operatorname{Exp}(a_k)+\operatorname{Exp}(b_k)\\
&\text{② 累加器}\quad && s_L=\operatorname{Sig}(c),\quad e_L=\operatorname{Exp}(c)\\
&\text{③ 对齐}\quad && e_{\max}=\max(e_0,\dots,e_L)\\
&\text{④ 截断}\quad && s'_k=\mathrm{RZ}_{Q_F}\big(s_k\,2^{e_k-e_{\max}}\big)\\
&\text{⑤ 求和}\quad && S=\sum_{k=0}^{L}s'_k\\
&\text{⑥ 输出}\quad && d=\rho\big(S\,2^{e_{\max}}\big)
\end{aligned}
$$

①与⑤两处都不舍入（乘积在定点里精确、求和也在定点里精确），④是唯一的截断点，⑥是唯一的浮点舍入。②里累加器 $c$ 只当第 $L$ 项处理，与 $L$ 个乘积同受对齐与截断，所以截断对象是 $L+1$ 项——误差界里的 $(L+1)$ 就来自这里。

记号按 [浮点数的表示](https://gucarpenter.github.io/zh/blog/floating-point-representation/)：$\operatorname{Sig}(x)=M\in[2^n,2^{n+1})$ 是带符号的整数尾数（含隐含前导 1），$Q_F=2^{-F}\mathbb{Z}$，量化步长 $\operatorname{quantum}=2^{e_{\max}-F}$。

三处与 IEEE 点积不同：

- **乘积不规格化**，$M_aM_b\in[2^{2n},2^{2n+2})$，作为规格化值落在 $[1,4)$ 而非 $[1,2)$，省掉乘法后的规格化移位，代价是对齐器多留两位整数位。
- **每项朝零截断**，误差方向与该项符号一致，同号时$L+1$ 项的损失同向叠加。
- **全部加完才规格化一次**，没有每步丢一点的链式损耗；代价是 $e_{\max}-e_k$ 无上界，指数差大时小项被整体吞掉，没有补偿。

误差因此分两段[^tc-err]：

$$
|err|\ \le\ \underbrace{(L+1)\,2^{e_{\max}-F}}_{L+1\text{ 项各丢不到一个 quantum}}\ +\ \underbrace{0.5\text{–}1\ \operatorname{ulp}}_{\text{第 6 步的 }\rho}
$$

换成输出 ulp 的口径：$\dfrac{(L+1)2^{e_{\max}-F}}{2^{E_d-n}}=(L+1)2^{\,n-F}$（取 $e_{\max}=E_d$）。Hopper 的 fp16 路径 $F=25$、$L=16$ 配 fp32 输出，得 $17\cdot2^{-2}=4.25$ ulp。

| 参数     | 含义                         | 取值[^tc-param]                    |
| ------ | -------------------------- | -------------------------------- |
| $L$    | 一次融合吃进的乘积项数 = 对齐字节数 / 元素宽度 | Ampere 8；Hopper 与 Blackwell 16   |
| $F$    | 对齐后保留的小数位数                 | Ampere 24；Hopper 与 Blackwell 25； |
| $\rho$ | 输出舍入方向                     | fp32 输出 RZ、fp16 输出 RNE           |

$K>L$ 时一条指令分多节，每节都把第 4、6 步各走一遍，误差按节数累加：同一条 `m16n8k16` 在 $L=8$ 的机器上舍入两次、在 $L=16$ 的机器上只舍入一次，因此在A100上比在H100上会多一次舍入误差。

[^754-ops]: IEEE (2019), Clause 5.4.1 "Arithmetic operations", p. 33: "Implementations shall provide the following formatOf general-computational operations, for destinations of all supported arithmetic formats", listing exactly addition, subtraction, multiplication, division, squareRoot and fusedMultiplyAdd; Clause 9 introduction, p. 58: "Clause 5 completely specifies the operations required for all supported arithmetic formats. This clause specifies additional operations that are recommended.".
[^cuda-dev]: NVIDIA, _CUDA Programming Guide_, Release 13.5, §5.6.3 "CUDA and IEEE-754 Compliance", p. 693: "All GPU devices follow the IEEE 754-2019 standard for binary floating-point arithmetic with the following limitations: ... There is no dynamically configurable rounding mode"; the same page recommends "the default settings of the nvcc compiler's floating-point options: -ftz=false, -prec-div=true, and -prec-sqrt=true".
[^hb-props]: Jean-Michel Muller et al. (2018), _Handbook of Floating-Point Arithmetic_, 2nd ed., §2.6 "Lost and Preserved Properties", p. 38: "If no overflow or underflow occurs, then P1 = RN(RN(a × b) × c) can differ from P2 = RN(a × RN(b × c)) but only slightly", associativity being the property that is lost while "floating-point addition and multiplication remain commutative"; the bound on $P_1/P_2$ used here is the ratio of two $(1\pm u)$ factors.
[^sterbenz]: Jean-Michel Muller et al. (2018), _Handbook of Floating-Point Arithmetic_, §4.2.1 "Exact addition", p. 99: "Lemma 4.1 (Sterbenz [572]). In a radix-β floating-point system with subnormal numbers available, if x and y are nonnegative finite floating-point numbers such that y/2 ≤ x ≤ 2y, then x − y is exactly representable.", with the same digit-count bound $M=M_x\beta^{\delta}-M_y\le M_y\le\beta^p-1$; p. 100: "$\lvert x-y\rvert$ can be less than $\beta^{e_{\min}}$. In such a case, the availability of subnormal numbers is required for Sterbenz's lemma to be applicable".
[^hb-exact]: Jean-Michel Muller et al. (2018), _Handbook of Floating-Point Arithmetic_, §4.2 "Exact operations", p. 100: "Theorem 4.2 (Hauser). If x and y are radix-β floating-point numbers, and if the number RN(x + y) is subnormal, then RN(x + y) = x + y exactly."; §4.3.1 "The Fast2Sum algorithm", p. 102: "s + t = a + b exactly; s is the floating-point number that is closest to a + b"; §4.4.1 "The 2MultFMA Algorithm", p. 110: "r1 + r2 = x1 · x2 exactly, and r1 = RN(x1 · x2)".
[^cuda-intr]: NVIDIA, _CUDA Programming Guide_, §5.6.6 "Built-In Arithmetic Operators", pp. 698-699: "The nvcc compilation flag -fmad=true ... enables contraction of floating-point multiplies and adds/subtracts into floating-point multiply-add operations", "x * y + z → __fmaf_rn(x, y, z): 0 ULP", "The nvcc compilation flag -prec-div=false ... x ∕ y → __fdividef(x, y): 2 ULP"; §5.6.9.1 Table 64, p. 709 lists the correctly rounded `__fdiv_[rn,rz,ru,rd]`; §5.6.9.2 Table 65, p. 710: "__fdividef(x, y) 2 for $\lvert y\rvert\in[2^{-126},2^{126}]$".
[^hb-sqrt]: Jean-Michel Muller et al. (2018), _Handbook of Floating-Point Arithmetic_, §7.7.3 "Managing subnormal numbers", p. 259: "Property 7.1. If x = mx · βex is a positive, finite floating-point number, the real number √x satisfies √x ∈ [β^emin, β^emax/2)", and its closing sentence "the floating-point square root neither underflows nor overflows"; the proof uses $p\le1-e_{\min}$.
[^cuda-sqrt]: NVIDIA, _CUDA Programming Guide_, §5.6.7.3 Table 55, p. 701: "sqrtf(x) • 0 ULP • 1 ULP with --use_fast_math"; §5.6.9, p. 697 names the switches that change this behaviour, "the nvcc floating-point optimization flags -prec-div=false, -prec-sqrt=false, and -fmad=true"; §5.6.9.3 Table 66, p. 711, whose substitution list contains no `sqrtf`.
[^hb-elem]: Jean-Michel Muller et al. (2018), _Handbook of Floating-Point Arithmetic_, §3.1.8 "Recommended functions", p. 77: "The standard recommends (but does not require) that the following functions should be correctly rounded"; §10.5 "The Table Maker's Dilemma", p. 395: "The real number f(x) cannot, in general, be represented with a finite number of digits.".
[^ptx-approx]: §9.7 instruction Notes: `rcp.approx.f32` "The maximum ulp error is 1 across the full range of inputs", p. 194; `sqrt.approx.f32` "The maximum relative error ... is 2-23", p. 197; `rsqrt.approx` "The maximum relative error for rsqrt.f32 ... is 2-22.9", p. 199; `sin.approx.f32` and `cos.approx.f32` "Range [-2pi .. 2pi] [-100pi .. +100pi] Error 2-20.5 2-14.7", the cos table reading 2-20.4 and 2-14.7, p. 202-204; `lg2.approx.f32` "The maximum absolute error is 2-22 when the input operand is in the range (0.5, 2). For positive finite inputs outside of this interval, maximum relative error is 2-22", p. 205; `ex2.approx.f32` "The maximum ulp error is 2 ulp ... across the full range of inputs", p. 207; `tanh.approx.f32` "The maximum relative error over the entire floating point range is 2-11", p. 208; `tanh.approx.f16` "The maximum absolute error for .f16 type is 2-10.987", p. 227.
[^sfu-oberman]: Stuart F. Oberman, Michael Y. Siu (NVIDIA), "A High-Performance Area-Efficient Multifunction Interpolator", ARITH-17 (2005), Abstract, p. 1: "Enhanced minimax approximations with quadratic interpolation minimize lookup-table sizes and datapath widths for fully-pipelined function approximation.".
[^tc-model]: Algorithm 7 (T-FDPA, three steps), p. 8: "Compute the exact unnormalized products for L pairs of multiplicands ... Compute the truncated fused sum for the L products and the accumulator c, where these L + 1 terms are aligned at their largest exponent, their significand bits are truncated to F fractional bits (i.e., RZ to fixed-point format QF := 2−F Z)"; Algorithm 5, p. 8, line 1: "L ← min(K, Lmax)".
[^tc-err]: Table V, p. 12 (T-FDPA row: fused summation $(L+1)2^{e_{\max}-F}$, output rounding 0.5ulp or 1ulp); §VI-A, p. 12: "This introduces an error of at most $(L+1)2^{e_{\max}-F}$. In output rounding, the error bound depends on ρ: RNE FP32 and RNE FP16 have an error bound of 0.5ulp, while RZ FP32 and RZ E8M13 have an error bound of 1ulp.".
[^tc-param]: Table III, p. 10 (Ampere BF16/FP16 rows $L_{\max}=8$, $F=24$; Hopper and Blackwell $16$, $25$); §IV-C, p. 11: "Turing, Ampere, and Ada Lovelace GPUs double Lmax to 16 bytes/size of input data type and increase F to 24 ... Hopper GPUs extend this trend, doubling Lmax to 32 bytes/size of input data type, increasing F to 25", and "The output rounding mode ρ depends on the data type of D: RZ for FP32 and RNE for FP16".
