# DevHire — Lab 3: SCSS 7-1 Architecture & Responsive Layout (Variant 09)

Лабораторна робота № 3 з дисципліни «Веб-технології та веб-дизайн» (КПІ, ННІПСА).
Повне оформлення макета засобами SCSS за архітектурою **7-1** (`@use` / `@forward`) та методологією **BEM**.

## Структура SCSS 7-1 (`src/scss/`)
- `abstracts/` — дизайн-токени (`_variables.scss`), функції (`rem`, `tint`, `shade`, `space`), міксини (`media-up`, `container`, `flex`, `grid-cols`, `text-style`, `focus-ring`, кастомна 12-колонкова сітка `row` / `col` із підтримкою `gutters`)
- `vendors/` — `_normalize.scss`
- `themes/` — CSS custom properties у `:root` (`_default.scss`)
- `base/` — `_reset.scss`, `_typography.scss`, `_animations.scss` (`opacity`/`transform` + `prefers-reduced-motion`), `_utilities.scss` (spacing + visibility), `_print.scss`
- `layout/` — `_grid.scss`, `_header.scss`, `_nav.scss`, `_footer.scss`
- `components/` — `_button.scss`, `_input.scss`, `_badge.scss`, `_card.scss`, `_pagination.scss`, `_table.scss`
- `pages/` — `_home.scss`, `_details.scss`, `_form.scss`
- `main.scss` — точка входу виключно з `@use`

## Команди
```bash
npm install
npm run dev
npm run lint
npm run build
```
