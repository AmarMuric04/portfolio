# CLAUDE.md

Guidance for Claude Code in this repo. Following this file is enough to match
the repo's bar; the `strict-reviewer` and `convention-checker` agents are an
optional final gate, not a crutch. Write code indistinguishable from the best
code already here.

@~/.claude/stacks/react-ts.md

## Project

Amar Murić's personal portfolio: a single-page app with Home, Projects,
Education and Experience pages.

Stack: React 18.3, TypeScript 5.7 (strict), Vite 6, TanStack Router 1.131
(file-based routes), Tailwind v4, Framer Motion 12, Nice Modal
(`@ebay/nice-modal-react`), usehooks-ts 3, dayjs, shadcn/ui primitives in
`src/components/ui`. Package manager: npm. Node per `.nvmrc`. No tests.

## Commands

```bash
npm run typecheck   # tsc --noEmit
npm run lint        # eslint .
npm run lint:fix    # eslint . --fix
npm run format      # prettier --write .
npm run dev         # vite on http://localhost:5173 (owner runs it)
```

- Never run `build`; Vercel builds `main` on deploy (there is no CI).
- `typecheck` and `lint` pass with zero problems (warnings included) after
  every change.

## Layout

- `src/routes/`: TanStack file routes (`createFileRoute("/x")({ component: XPage })`).
- `src/components/`: `layout/` (`AppLayout`, `Header`), `pages/`, `modals/`
  (Nice Modal modals), `shared/`, `ui/` (shadcn, never linted).
- `src/assets/`: static content as `as const` data (`WORK`, `OTHER_WORK`,
  `EDUCATION`, `EXPERIENCE`, `WORK_HIGHLIGHTS`, `WORK_READMES`, `TECH_NAMES`,
  `TECH_ICONS`, `TECH_CATEGORIES`, `EMAIL_ADDRESS`, `SITE_URL`) and the SVG
  icon components (`svgs.tsx`).
- `src/hooks/`: reusable hooks (`useTheme`, `useIntersectionObserver`).
- `src/lib/`: framework-free helpers (`cn` in `utils.ts`, project filters,
  dates).

## Docs

- Before changing colours, surfaces, radii or text styles, read
  `docs/design-system.md` (token mapping, radius scale, the seven type styles).

## Systems

- Content data: shapes are inferred from the `as const` data; don't hand-write
  a parallel type for it. Constrain data with `satisfies` (every `WORK` tech
  must be one of `TECH_NAMES`).
- Head tags: every page's `<head>` goes through the shared `PageHelmet`
  (`title`, `description`, `keywords`, `path`).
- Theme: `useTheme` sets `data-theme` on `<html>` and persists the choice; the
  tokens in `src/index.css` switch with it. The saved theme is applied by an
  inline script in `index.html` before first paint; keep it in sync with
  `useTheme`.
- Persisted state goes through `useLocalStorage` from `usehooks-ts`, never
  `localStorage` + `useState`/`useEffect` by hand.
- Modals: every modal is `NiceModal.create(...)` in `src/components/modals/`,
  renders the shared `Modal` shell, and is opened with
  `useModal(XModal).show(args)`. Never render a modal inline or keep
  open/closed state by hand.
- Animated numbers and widths run on Framer motion values (`useMotionValue`,
  `animate`), never on a `setInterval` + `useState` loop.

## Differences from the stack file

- Motion: this repo uses `framer-motion`, not `motion/react`. Reduced motion is
  handled by `MotionConfig` in `AppLayout`.
- Colour literals are allowed only for third-party brand logos in
  `src/assets/svgs.tsx` and keyframe values handed to Framer Motion
  (`textShadow` arrays), which can't animate CSS variables.

## Components

- Reuse, don't rebuild. If the existing control lives inside a single
  consumer, extract it to `shared/` first. If a shared or shadcn component
  lacks a style you need, extend it with a prop rather than building a one-off
  in the consumer.
- Tabs are `UnderlineTab` (animated underline, pill focus), never shadcn's
  `line` variant. Site navigation passes `to` and renders plain links with
  `aria-current`, never a `Tabs` tablist; in-page tabs pass `value` inside
  `Tabs`.
- Buttons are `ActionButton` with `variant` `primary` (one per card),
  `secondary` or `ghost`; buttons that navigate are links (`ActionButton
  asChild` around a `Link`). Links out are `ExternalLinkButton`.
- Readability over performance.

## Code layout

- File order: imports, module constants and tables, private child components
  and helpers, then the exported component.
- JSX: one blank line between sibling sections, the block-level children of a
  layout container (blocks, lists, conditionals, child components). A unit
  that reads as one thing stays together with no blank line: an icon and its
  label inside a button or link, a heading and its subtitle, a `<strong>`
  label and the value it labels.
- Derivation belongs inline at the call site or in `src/lib`. A small shared
  presentational component that removes real markup duplication is fine; the
  one-off rule targets utilities, not components.

## Styling

- Tailwind classNames only. Never `<style>` tags.
- New colour tokens go in `src/index.css`.
- No em-dashes in data either (`src/assets`); use a comma, colon, parentheses
  or a full stop.
- Separate items with spacing, a comma in running text, or a line break.
- Every interactive element keeps the global `:focus-visible` ring. Removing
  an outline requires replacing it with `focus-visible:outline-*` classes.
- Unlike the stack file, there is no shared timing scale: animations default
  to `ease-out`, 0.2-0.3s (never over 1s); hover `ease` 200ms. The theme
  reveal and nav icon drop are the only exceptions.
- Zero layout shift: images get an explicit size or aspect ratio (`size-16`,
  `aspect-[1.9]`); lazily rendered content (`wasInView`) keeps its box while
  hidden.

## Folders

- Components used only by one page are folders directly inside that page's
  folder (`pages/HomePage/…`), never in a `components/` subfolder.
