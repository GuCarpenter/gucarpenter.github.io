# GuCarpenter’s Cabin design system

The reading column comes first. Keep articles and post previews on the page
background; reserve bordered panels for supporting material such as the table
of contents, topics and projects. Use sky blue for navigation and interaction,
not for decorative body text. English and Chinese share one layout and theme.

## Where to change things

| File | Responsibility |
| --- | --- |
| `src/styles/tokens.css` | Tailwind theme, semantic colors, dark overrides, font stack and panel radius |
| `src/styles/global.css` | CSS entry point, base styles, keyboard focus and motion preferences |
| `src/styles/components.css` | Shared UI classes; utilities can override layout at the call site |
| `src/styles/prose.css` | Long-form typography, code, MathML, tables and footnotes |
| `src/components/ui/TagLink.astro` | Shared topic and tag links |
| `src/layouts/Layout.astro` | Responsive page shell and sidebar |

## Color roles

Use semantic utilities in templates. For example, `bg-surface text-copy` works
in either mode. The `.dark` class on the document changes the variables; do
not repeat light/dark pairs in every component. For a new role, define both
values in `tokens.css` before using it. Reserve raw colors for specific meanings
such as project status, brand icons or syntax highlighting.

| Role | Use |
| --- | --- |
| `bg-canvas` / `bg-surface` | Page / raised panel or menu |
| `bg-subtle` / `border-line` | Inset background / divider |
| `text-heading` / `text-ink` | Titles / default foreground |
| `text-copy` / `text-muted` | Descriptions and prose / dates and metadata |
| `text-link` / `hover:text-link-hover` | Interactive text and hover emphasis |
| `bg-tint` / `hover:bg-tint-hover` | Topic chips |
| `bg-accent` | Progress and active indicators, not small text |

## Type and spacing

- Use Noto Sans with Noto Sans SC for Chinese. Set `lang` on the page and on
  passages that switch languages. Chinese prose uses a 1.9 line height.
- Use one `h1.page-title` per page (30px, then 36px from `sm`). Use
  `.entry-title` for 24px preview headings and `.entry-meta` for 14px dates,
  categories and reading times. Choose heading levels by document structure.
- Use `prose prose-lg dark:prose-invert` for long-form content. Keep inline math
  in the sentence. Display MathML and wide tables scroll locally; do not hide
  overflow on the page. Leave syntax highlighting to the code renderer.
- Use the Tailwind spacing scale: `gap-2` for related controls, `gap-4` within
  previews, `p-6` inside panels, `space-y-8` in the sidebar and `space-y-12`
  between article previews. Place external margins on the parent or call site.
- Keep the `max-w-5xl` shell. Stack content before the sidebar below `lg`;
  use the 8/4 grid above it. Let metadata and tags wrap instead of truncating.

## UI recipes

```astro
---
import TagLink from "../components/ui/TagLink.astro";
---
<section class="panel space-y-4">
  <h2 class="text-lg font-bold text-heading">Topics</h2>
  <div class="flex flex-wrap gap-2">
    <TagLink href="/blog/topics/math" label="Math" />
  </div>
  <a class="btn btn-primary" href="/blog">All posts</a>
</section>
```

Use localized URLs and translated labels in production. Use an anchor to
navigate and a native `<button type="button" class="btn">` for actions. Set
`disabled` on unavailable buttons; CSS handles the visual state. Reserve
`btn-primary` for the main action. Use `.group` on a preview to activate its
`.entry-title` hover style. Keep links in article text underlined.

## Review before publishing

1. Run `npm run build` and `npm run preview`. Check `/`, `/zh/`, `/blog/`,
   `/projects/` and an article containing math and code.
2. Check light and dark mode at 360px and 1280px. Long headings and tags
   should wrap. Only the wide content itself should scroll horizontally.
3. Tab through navigation, links and pagination. Preserve visible focus,
   provide translated names for icon buttons, and avoid hover-only actions.
4. Target WCAG AA contrast (4.5:1 for normal text, 3:1 for large text).
   Pair status colors with labels. With reduced motion enabled, avoid smooth
   scrolling and nonessential animation.
