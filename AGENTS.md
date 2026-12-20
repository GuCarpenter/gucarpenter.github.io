# Repository guide

This is a bilingual Astro site styled with Tailwind CSS and deployed to GitHub Pages. Use Node.js 22 (matching CI) and npm from the repository root.

## Making changes

- English routes live in `src/pages/` and Chinese routes under `src/pages/zh/`. Edit shared views in `src/components/pages/` rather than duplicating changes in route files.
- Add translated UI strings to `src/i18n/ui.ts` and use the helpers in `src/i18n/utils.ts`.
- Read `DESIGN.md` before UI work. Reuse existing tokens and components. Write complete Tailwind class names so the build can detect them.
- Blog posts and projects live in `src/content/blog/` and `src/content/projects/`. Follow the frontmatter schemas in `src/content.config.ts`. Set `lang: zh` for Chinese entries; the default is English.
- Follow `.prettierrc.json` and limit formatting to files you change. Do not edit generated files in `.astro/` or `dist/`.

## Running and checking the site

- `npm ci` installs dependencies from the lockfile. `npm run dev` starts the development server.
- For Astro or TypeScript changes, run `npm run astro -- check` to catch type and template errors.
- For site or content changes, run `npm run build`. This generates the site and the Pagefind search index. Use `npm run preview` to test search against the built site.
- For UI changes, check the affected routes in both languages, light and dark modes, and at narrow and wide viewport sizes.
