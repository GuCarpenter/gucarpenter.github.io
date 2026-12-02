---
title: "Floating-Point Arithmetic"
description: "IEEE 754's six required operations and CUDA's approximate SFU and tensor-core paths."
pubDate: 2026-12-02
tags:
  - floating-point
  - computer-architecture
  - numerical-analysis
  - cuda
lang: "en"
---

IEEE 754 specifies [浮点数的表示](https://gucarpenter.github.io/blog/floating-point-representation/) and [浮点数的舍入和转换](https://gucarpenter.github.io/blog/floating-point-rounding-and-conversion/), and it also specifies arithmetic on floating-point numbers. The standard makes only six operations mandatory; the rest are recommendations[^754-ops], and real implementations often depart from them for speed[^cuda-dev].

## The Operation Contract

The arithmetic rule IEEE 754 states is also the ideal one: compute the exact result at infinite precision, then press it into the destination format under the current rounding-direction attribute.

That rule carries three properties for any implementation that follows IEEE 754 arithmetic:

1. **The result is unique.** Same format, same inputs, same rounding mode, same result, whatever the implementation. Cross-vendor, cross-compiler numerical comparison becomes possible.
2. **It is monotone.** With one operand fixed, addition, multiplication (same sign) and square root are monotone in the other operand.
3. **The relative error is bounded.** In range, default rounding gives $fl(x\circ y)=(x\circ y)(1+\delta)$ with $|\delta|\le u$.

Of the laws that always hold in integer arithmetic — commutativity, associativity, distributivity — only commutativity survives.

Take the associativity of addition. In bf16 $t=8$; choose $a=2^{t+1}=512$, $b=-2^{t+1}=-512$, $c=1$. Then $b+c$ lands in the next binade down (where $\operatorname{ulp}=2$), exactly half an $\operatorname{ulp}$ away from $b$, and ties-to-even sends it back to $b$; while $a+b$ is exactly zero, so adding $c$ leaves 1:

$$
RN\big(a+RN(b+c)\big)=0,\qquad RN\big(RN(a+b)+c\big)=1 ,
$$

Multiplication does better: with no overflow, either order leaves a bounded relative error[^hb-props].

For $P_1=RN(RN(a\times b)\times c)$ and $P_2=RN(a\times RN(b\times c))$:

$$
\frac{P_1}{P_2}=1+\epsilon,\qquad |\epsilon|\le \frac{(1+u)^2}{(1-u)^2} - 1 = \frac{4u}{(1-u)^2}
$$

## The Six Required Operations

### Addition and Subtraction

Subtraction in floating point is isomorphic to addition: flipping the sign bit of the second operand turns one into the other.

Addition differs from the other operations in that a correct implementation first shifts one significand to align exponents, and rounds once at the end. That is why a large addend swallows a small one, as in the bf16 associativity example above.

Subtraction has a striking property: when the two numbers are close, the difference carries no rounding error. This is **Sterbenz's lemma**: for same-sign $x,y$ with $y/2\le x\le 2y$, $x-y$ is exact[^sterbenz]. Proof:

Assume $x\ge y$ (the difference does not depend on order), so the condition reads $y\le x\le 2y$. Write $x=m_x2^{E_x-n}$ and $y=m_y2^{E_y-n}$ with integers $m_x,m_y\in[2^n,2^{n+1})$, and let $g=2^{E_y-n}$: $x\ge y$ already guarantees $E_y\le E_x$, so $g$ is the finer of the two grids and both operands are integer multiples of it.

$x\le 2y<2^{E_y+2}$ gives $E_x\le E_y+1$, so $k=E_x-E_y\in\{0,1\}$ and the difference is $(m_x2^{k}-m_y)g$ in units of $g$.

The digit count follows directly from $x\le 2y$: it gives $m_x\le m_y$, hence $0<2m_x-m_y\le m_y$ for $k=1$ and $|m_x-m_y|<2^n\le m_y$ for $k=0$. Together,

$$
|m_x2^{k}-m_y|\le m_y<2^{n+1}=2^{t},
$$

so the difference always fits in $t$ significand bits and $RN(x-y)=x-y$. This step assumes subnormals are available: $|x-y|$ can fall below $2^{E_{\min}}$, and only the subnormal range keeps those bits[^sterbenz].

Ordinary addition loses information, and Sterbenz's lemma recovers exactly the part that was lost, $e$. For $|x|\ge|y|$,

$$
s=x+y,\qquad z=s-x,\qquad e=y-z
$$

yields $s=RN(x+y)$ and $x+y=s+e$: the sum is exactly representable as two floating-point numbers[^hb-exact]. The prerequisites are round-to-nearest and $|x|\ge|y|$; that size relation keeps both subtractions $s-x$ and $y-z$ inside the Sterbenz interval, so both are exact. This theorem is the basis of compensated summation.

Addition has a third property: if $RN(x+y)$ lands in the subnormal range, the addition carries no rounding error, because both operands are integer multiples of the smallest subnormal[^hb-exact].

### Multiplication

The exact product of two $t$-bit significands needs $2t$ bits; rounding presses it back into $n$ bits.

That product is often exact in a wider format. fp16 times fp16 needs $2\times11=22$ significant bits and bf16 times bf16 needs $16$; both fit inside fp32's 24, which is why fp32 serves as the usual accumulator.

### Fused Multiply-Add

Fused multiply-add (FMA) is a central operator in computer architecture. It treats $x\cdot y+z$ as one operation — exact product, exact addition, one rounding — gaining speed and losing less to rounding. A fp32 example shows the difference.

Take $x=y=1+2^{-22}$ and $z=-(1+2^{-21})$. The exact product is $1+2^{-21}+2^{-44}$; rounding it on its own gives `3f800004`. The fused path rounds once at the end and returns `29800000`, that is $2^{-44}$; multiply-then-add rounds $2^{-44}$ away in the first step, and the following cancellation against $z$ leaves `00000000`.

Two FMAs compute an exact product. *Let $p=RN(xy)$ and $e=\mathrm{fma}(x,y,-p)$; then $e$ is the exact value of $xy-p$, so $xy=p+e$ holds exactly[^hb-exact]. The proof follows the Sterbenz skeleton: find the common grid, then count the digits the multiple needs.

Write $x=m_x2^{E_x-n}$, $y=m_y2^{E_y-n}$, $p=m_p2^{E_p-n}$ with integer $m_x,m_y,m_p$. The exact product is $m_xm_y2^{E_x+E_y-2n}$, so the grid spacing is $2^{E_x+E_y-2n}$, finer than the $2^{E_p-n}$ that $p$ lives on; the error $\delta=xy-p$ is therefore an integer multiple of the fine grid, and $|\delta|\le\tfrac12\operatorname{ulp}(p)=2^{E_p-n-1}$.

The digit count here has a different source than in Sterbenz. $m_x,m_y<2^{n+1}$ gives $xy\in[2^{E_x+E_y},2^{E_x+E_y+2})$. Carrying into the upper boundary $2^{E_x+E_y+2}$ would require $xy$ to fall within half an $\operatorname{ulp}=2^{E_x+E_y-n}$ of it; the largest product is $(2^{n+1}-1)^2\,2^{E_x+E_y-2n}$, which stays $(2^{n+2}-1)2^{E_x+E_y-2n}\approx4\cdot2^{E_x+E_y-n}$ below the boundary, far more than the strip, so $p$ stays under the boundary and $E_p-E_x-E_y\in\{0,1\}$. In fine-grid units the multiple of $\delta$ is at most

$$
\frac{2^{E_p-n-1}}{2^{E_x+E_y-2n}}=2^{\,E_p-E_x-E_y+n-1}\le 2^{n}=2^{t-1},
$$

so $\delta$ fits in $t$ significand bits, $\mathrm{fma}(x,y,-p)=RN(\delta)=\delta$, and the two pieces give $xy=p+\delta$ exactly. The widths line up too: $p$ and $\delta$ take $t$ bits each, $2t$ in total, exactly the width an exact product needs. This step splits $2t$ bits into two $t$-bit halves.

In GPU implementations, addition, subtraction and multiplication all normalize into an FMA. The CUDA compiler enables `-fmad=true` by default, which means the FMA path[^cuda-intr].

### Division

An exact quotient need not have a finite representation, $1/3$ for instance; meeting IEEE's "one rounding" needs an extra decision step whose criterion is the remainder, since the quotient bits alone do not answer it. Correctly rounded division is slow, so an approximate implementation usually exists alongside. CUDA has `__fdiv_rn`, which follows IEEE rounding, and `__fdividef`, which only guarantees 2 ulp. The `/` operator picks a function from the `-prec-div=` switch and follows IEEE rounding by default[^cuda-intr].

### Square Root

$\sqrt{x}$ is the only unary numerical operation in the required set, and its range behaviour is unique among all operations: **it neither overflows nor underflows**. The derivation takes three lines[^hb-sqrt]. The smallest positive value is the smallest subnormal $2^{E_{\min}-n}$, so its root is at least $2^{(E_{\min}-n)/2}$; every binary 754 format satisfies $t=n+1\le1-E_{\min}$, that is $n\le-E_{\min}$, so $(E_{\min}-n)/2\ge E_{\min}$ and the lower bound is

$$
\sqrt{x}\ \ge\ 2^{(E_{\min}-n)/2}\ \ge\ 2^{E_{\min}} .
$$

On the upper side $x<2^{E_{\max}+1}$ gives $\sqrt{x}<2^{(E_{\max}+1)/2}\le2^{E_{\max}}$. Both ends sit inside the normalized range, so neither overflow nor underflow occurs.

Like division, square root has a correctly rounded tier and an approximate one, switched by `-prec-sqrt=`. At the default `-prec-sqrt=true`, `sqrtf` goes through `__fsqrt_rn` and follows IEEE; with `-prec-sqrt=false` it degrades to a single `MUFU.SQRT` with at most 1 ulp error[^cuda-sqrt].

## Operations Outside the Requirement

Beyond the six required operations, IEEE also recommends a large set[^hb-elem]. In practice these take approximate implementations that only promise an error of a few ulp.

### CUDA SFU Instructions

CUDA's SFU natively supports eight instructions (SASS `MUFU`), each matching one mathematical function. The table gives the error of the **raw instruction**:

| Function | Opcode | Error bound |
| --- | --- | --- |
| $1/x$ | `MUFU.RCP` | $\le1$ ulp over the full range |
| $1/\sqrt{x}$ | `MUFU.RSQ` | relative error $\le2^{-22.9}$ over all positive inputs |
| $\sqrt{x}$ | `MUFU.SQRT` | relative error $\le2^{-23}$ over all positive inputs |
| $2^x$ | `MUFU.EX2` | $\le2$ ulp over the full range |
| $\log_2x$ | `MUFU.LG2` | absolute error $\le2^{-22}$ on $(0.5,2)$; relative error $\le2^{-22}$ outside it, that is $2\text{–}4$ ulp |
| $\sin x$ | `MUFU.SIN` | absolute error $\le2^{-20.5}$ on $[-2\pi,2\pi]$; the bound relaxes to $2^{-14.7}$ on $[-100\pi,100\pi]$ |
| $\cos x$ | `MUFU.COS` | absolute error $\le2^{-20.4}$ on $[-2\pi,2\pi]$; the bound relaxes to $2^{-14.7}$ on $[-100\pi,100\pi]$ |
| $\tanh x$ | `MUFU.TANH` | **measured** relative error $\le2^{-16.5}$; the document states $2^{-11}$, about $50$ times looser |

The table transcribes the instruction Notes of PTX ISA 9.5 §9.7[^ptx-approx]. The measured `MUFU.TANH` error differs from the document by about 50×.

Three ways of stating an error appear here. For functions whose value approaches 0 the error is absolute (recall that relative error breaks down in the subnormal range). Otherwise relative error or ulp is preferred.

Implementations mostly use a piecewise lookup table with quadratic interpolation[^sfu-oberman].

### Tensor Core Instructions

CUDA's Tensor Core is an extension of the FMA: it forms the dot product of $K$ pairs at once. Its computational model follows.

The fp32 mixed-precision path is a **fused dot-product-add** (FDPA): the $K$ products and the accumulator are aligned once, truncated once, rounded once. The whole behaviour is fixed by three parameters $(L,F,\rho)$:[^tc-model]

$$
\begin{aligned}
&\text{input}\quad a_0,\dots,a_{L-1},\ b_0,\dots,b_{L-1},\ c\\
&\text{parameters}\quad L,\ F,\ \rho \qquad \text{output}\quad d
\end{aligned}
$$

$$
\begin{aligned}
&\text{① exact products}\quad && s_k=\operatorname{Sig}(a_k)\operatorname{Sig}(b_k),\quad e_k=\operatorname{Exp}(a_k)+\operatorname{Exp}(b_k)\\
&\text{② accumulator}\quad && s_L=\operatorname{Sig}(c),\quad e_L=\operatorname{Exp}(c)\\
&\text{③ alignment}\quad && e_{\max}=\max(e_0,\dots,e_L)\\
&\text{④ truncation}\quad && s'_k=\mathrm{RZ}_{Q_F}\big(s_k\,2^{e_k-e_{\max}}\big)\\
&\text{⑤ summation}\quad && S=\sum_{k=0}^{L}s'_k\\
&\text{⑥ output}\quad && d=\rho\big(S\,2^{e_{\max}}\big)
\end{aligned}
$$

Steps ① and ⑤ do not round (products are exact in fixed point, and so is the sum), ④ is the only truncation and ⑥ the only floating-point rounding. In ② the accumulator $c$ enters as the $L$-th term only, aligned and truncated like the $L$ products, so $L+1$ terms are truncated — the $(L+1)$ in the error bound comes from here.

Notation follows [浮点数的表示](https://gucarpenter.github.io/blog/floating-point-representation/): $\operatorname{Sig}(x)=M\in[2^n,2^{n+1})$ is the signed integer significand including the hidden leading 1, $Q_F=2^{-F}\mathbb{Z}$, and the quantization step is $\operatorname{quantum}=2^{e_{\max}-F}$.

Three points differ from an IEEE dot product:

- **Products are not normalized**: $M_aM_b\in[2^{2n},2^{2n+2})$, so a normalized value sits in $[1,4)$ instead of $[1,2)$. This drops the post-multiply normalization shift, and costs the aligner two more integer bits.
- **Each term truncates toward zero**, so its error points the way the term's own sign does, and $L+1$ same-sign terms lose in the same direction.
- **Normalization happens once, after the whole sum**, with no chain of per-step losses; the price is that $e_{\max}-e_k$ has no bound, so when exponents are far apart a small term is swallowed whole, uncompensated.

The error therefore splits into two parts[^tc-err].

$$
|err|\ \le\ \underbrace{(L+1)\,2^{e_{\max}-F}}_{L+1\text{ terms, each short of one quantum}}\ +\ \underbrace{0.5\text{–}1\ \operatorname{ulp}}_{\rho\text{ at step 6}}
$$

In output ulps, $\dfrac{(L+1)2^{e_{\max}-F}}{2^{E_d-n}}=(L+1)2^{\,n-F}$ (taking $e_{\max}=E_d$). The Hopper fp16 path with $F=25$, $L=16$ and fp32 output gives $17\cdot2^{-2}=4.25$ ulp.

| Parameter | Meaning | Value[^tc-param] |
| --- | --- | --- |
| $L$ | product terms one fusion takes = alignment bytes / element width | Ampere 8; Hopper and Blackwell 16 |
| $F$ | fraction bits kept after alignment | Ampere 24; Hopper and Blackwell 25; |
| $\rho$ | output rounding direction | RZ for fp32 output, RNE for fp16 output |

When $K>L$ one instruction splits into sections, and each section repeats steps 4 and 6, so error accumulates per section: the same `m16n8k16` rounds twice on an $L=8$ machine and once on an $L=16$ machine, so A100 carries one more rounding error than H100.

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
