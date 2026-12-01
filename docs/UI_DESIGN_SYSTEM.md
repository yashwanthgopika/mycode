# LEARNFLOW — UI Design System

## Tokens (`variables.css`)
Colors exactly as specified in the brief (bg-primary #0B1020 ... border #273449). Additions:
- **Spacing** (4px scale): --space-1 4px, 2 8, 3 12, 4 16, 5 24, 6 32, 7 48, 8 64.
- **Type**: system stack `-apple-system, "Segoe UI", Roboto, Inter, sans-serif`; sizes xs 12 / sm 14 / base 16 / lg 18 / xl 22 / 2xl 28 / 3xl 36; weights 400/500/600/700; line-heights 1.4/1.6.
- **Radius**: sm 8, md 12, lg 16, full 999.
- **Shadows**: sm, md (cards), lg (modals/dropdowns) — low-opacity black, no glow.
- **Transitions**: fast 120ms, base 200ms, slow 320ms, ease-out.
- **Layout**: sidebar 260px (collapsed 76px), topbar 64px, content max 1320px.
- **Z-index**: base 1, sticky 100, dropdown 200, drawer 300, modal 400, toast 500.
- **Breakpoints** (documented; CSS media queries use literal values): 1280, 1024, 768, 430.

## Layout
Desktop: fixed sidebar + sticky top bar + scrolling content. <=1024px: sidebar collapses to icons; <=768px: off-canvas drawer with overlay, focus trap, Esc to close. Content grid: 12-col CSS grid, cards span 12/6/4/3 by breakpoint.

## Components
Button (primary/secondary/ghost/danger, sizes), Input/Select/Textarea with inline errors, Card, Stat card, Progress bar (role=progressbar), Badge (status/priority), Tabs, Modal (focus trap, labelled), Dropdown, Toast (aria-live), Tooltip (charts), Skeleton, Empty state, Error state, Table -> stacked cards on mobile, Pagination.

## Charts (SVG, hand-written)
Weekly bar chart (Mon-Sun) with hover/focus tooltips; line/area for monthly; horizontal bars for course-wise; heatmap grid (last 12 weeks). All use `viewBox` for responsiveness and include a visually hidden data table for accessibility.

## Pages (HTML files per brief)
dashboard, courses, course-details, lesson (added: lesson experience needs its own page), assignments, assignment-details, activity, planner, achievements, notes, settings, login, register, forgot-password (added), reset-password (added).

## Accessibility & rules
Semantic landmarks, skip link, visible focus ring (--primary), 4.5:1 contrast, `prefers-reduced-motion` respected, keyboard-navigable search (arrow keys, Enter, Esc), 44px touch targets. No inline JS/CSS, no `innerHTML` with data, no CDN or remote fonts/icons: icons are an inline SVG sprite file (`assets/img/icons.svg`) referenced via `<use>`.

## Dashboard composition (Gate 1)
Welcome header + quick actions -> 4 stat cards -> weekly chart (8 cols) + today's plan (4 cols) -> course progress cards -> upcoming assignments + recent activity.
