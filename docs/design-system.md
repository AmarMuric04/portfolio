# Design system

Token, radius and type mapping for the portfolio UI. Moved verbatim from
CLAUDE.md. The tokens themselves live in `src/index.css`.

## Colour tokens

- Colors are the design-system tokens in `src/index.css`, used as Tailwind
  classes. Page `bg-ground`; header, cards, panels and modals `bg-surface` with
  `border-hairline` and `shadow-surface` (`shadow-overlay` for modals and the
  filter panel, `shadow-accent` for the header once content scrolls under it); anything nested in a surface `bg-inset` with `border border-hairline`. Headings and icons
  `text-ink`, running text `text-text`, dates and helper lines
  `text-text-muted`. Filled sage controls `bg-accent text-on-accent`; sage as
  text `text-accent-text`; quiet selected states `bg-accent-tint`; toggle
  tiles are borderless solid fills (`bg-inset` off, `bg-accent text-on-accent`
  on, `bg-danger text-on-danger` excluded). Tech logos are monochrome
  (`fill-current`), never brand-coloured. Meaningful edges `border-border-strong`.
  Status badges are filled: `bg-status-live` / `-development` / `-archived`
  with `text-on-status`; tags `bg-inset text-text` or `bg-accent text-on-accent`.
- Never a Tailwind palette color (`green-400`, `white`, `gray-500`), never
  translucent white or `backdrop-blur` on a surface that doesn't overlap
  content (the modal overlay is the one blur).

## Radius scale

- Radius scale: surfaces (header, cards, modals, panels, floating buttons)
  and the Home portrait `rounded-2xl`; tiles nested inside a surface (tech tiles, lists, images)
  `rounded-xl`; buttons and chips `rounded-lg`; badges and gallery indicators
  `rounded-md` (indicator dots `rounded-xs`). `rounded-full` only for shapes
  that are meant to be round (progress bars, icon circles). A child inset
  ≤8px inside a rounded parent gets the parent radius minus the inset. Never
  introduce another radius.

## Type styles

- Type: only the seven styles `text-display` (Home name only),
  `text-page-title` (each page's `h1`), `text-card-title` (card and modal
  `h2`), `text-lead` (intros, Home bio), `text-body`, `text-label` (buttons,
  chips, nav, small headings), `text-caption` (tags, badges, dates). One `h1`
  per page; cards and modals are `h2`; anything inside them `h3` or text.
