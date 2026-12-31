# Puzzle Design System

> ⚠️ **Work in progress.** Foundations (color primitives + semantic theme) are in. Typography, components, and the web-app UI kit come next.

## Index

| File | What |
|---|---|
| `colors.css` | The complete primitive color scale — hues, alpha ramps, neutrals. The **only** file in the system where raw hex / rgba values live. Cards live under the **Colors** group. |
| `theme.css`  | Semantic tokens (`--surface-*`, `--text-*`, `--icon-*`, `--accent-*`, `--outline-*`) with dark + light mappings. Components reference these — never `colors.css` directly. Cards live under the **Themes** group. |
| `sizes.css`  | Sizing tokens — component heights (`--component-height-sm` → `--component-height-xxl`). Cards live under the **Sizes** group. |
| `radius.css`  | Border-radius scale (`--radius-none` → `--radius-full`). Cards live under the **Radius** group. |
| `spacing.css` | Spacing scale (`--space-xs` → `--space-4xl`). Cards live under the **Spacing** group. |
| `typography.css` | Type system — primitive scale (sizes, weights, line-heights, families) + semantic tokens (`--font-h*`, `--font-body-*`, `--font-button-*`, etc.). Loads **Inter** + **JetBrains Mono** from Google Fonts. Cards live under the **Typography** group. |
| `shadow.css` | One mode-invariant shadow token (`--shadow`). Cards live under the **Shadow** group. |
| `buttons.css` | Button system — 9 types (Primary, Secondary, Tertiary, Destructive, Destructive Secondary, Monetize, Monetization Secondary, Special, Special Secondary) × 3 sizes (L 44 / M 36 / S 28) × 6 states (Default, Hover, Focused, Pressed, Loading, Disabled), with `.btn-accessory` left/right slots and an icon-only square variant. Filled types (Primary/Destructive/Monetize/Special) carry a contrasting foreground; Secondary + Destructive Secondary share the neutral secondary ramp; Tertiary + Monetization Secondary + Special Secondary sit on the transparent ghost ramp, told apart by their outline (Monet 2nd = yellow border + monetize label; Special 2nd = purple border + glow + neutral label). All fills come from `--fill-button-{variant}-{state}` theme tokens. Cards live under the **Buttons** group. |
| `tags.css` | Tag system — 7 types (Regular, Positive, Innovative, Monetization, Numeric, Numeric special, Optional) × 2 sizes (S 20 / M 28), Regular with Default/Hover/Focus states, plus 5 status dots and optional brand-logo / icon / dismiss slots. All values reference semantic theme tokens. Cards live under the **Tags** group. |
| `text-fields.css` | Text-field system — three levels (`.accessory` in-input slot, `.text-input` box, `.field` wrapper) × 3 sizes (L 44 / M 36 / S 28) × 5 states (Default, Hover, Focus, Error, Disabled), with pre-text, secondary value, left/right accessories, and Field `Type` variants (Regular, Tel, Date, Password, Verification). Border is the state signal; all values reference semantic theme tokens. Cards live under the **Text fields** group. |
| `checkboxes.css` | Checkbox system — two levels (`.checkbox-control` box + `.checkbox` row) × 3 sizes (Large 24/18, Default 24/16, Small 20/14) × No/Yes/Indeterminate × 5 states (Default, Hover, Focused, Pressed, Disabled) × Error, with optional secondary text, error message, and shared `.input-accessory` cluster. All values reference semantic theme tokens. Cards live under the **Checkboxes** group. |
| `radios.css` | Radio system — two levels (`.radio-control` dial + `.radio` row) × 2 sizes (Large 24/18/8, Default 20/14/6) × 5 states (Default, Hover, Focused, Pressed, Disabled) × Error, with optional secondary text, error message, and an `.input-accessory` cluster (Optional/AI tags reuse Tags, help icon, + button). All values reference semantic theme tokens. Cards live under the **Radios** group. |
| `switches.css` | Switch system — 2 values (Off / On) × 4 states (Default, Hover, Focus, Disabled), with optional trailing label. On inverts: a solid `--fill-transparent-most-highlight` track (white dark / black light) with an inverted `--fill-inverted-most-highlight` knob; Off is a translucent track + hairline border with a solid knob. Track 26×15, all values reference mode-aware theme tokens. Cards live under the **Switches** group. |
| `avatars.css` | Avatar system — 2 types (Single disc / Multiple cluster) × 3 sizes (32 / 24 / 20), initials scaling 14/13/10px medium. Fill `--fill-special-base` (purple reference; per-user via `.avatar--{family}` accent fills), initials always `--icon-button` (black) — mode-invariant, no per-mode blocks. Multiple overlaps a uniform 6px, ringed in `--outline-panel-base`, with a plain-text `+N` count (`--text-primary` 13px) 4px to the right. Cards live under the **Avatar** group. |
| `menu.css` | Menu system — composed inside-out: `.left-access` (Icon / Logo / Radio / Checkbox) + `.actions` (Icon / Switch) slots, `.menu-item` rows (State Default/Hover/Active × isDangerous × Size S 28 / L 36, with secondary label + mono shortcut keys), and the `.menu` floating panel (search · segmented control · ruled sections with titles · action bar). Uses `--surface-elevated` over an opaque base + the shared `--shadow`; slots reuse Radio/Checkbox/Switch/Button components. Cards live under the **Menu** group. |
| `tabs.css` | Tabs system — `.tab-toggle` (State Default/Hover/Active/Disabled × isSelected × Size S 36 / L 52, optional leading icon) + `.tab-group` row. Active tab marked by a 2px `--outline-most-highlight` underline + `--text-highlight` medium label; inactive tabs reserve the space with a 4px transparent bottom border so heights never shift; the group draws a 1px `--outline-subdue` baseline the underline overlaps. All values reference mode-aware theme tokens. Cards live under the **Tabs** group. |
| `title-bar.css` | Title-bar assembly — `.title-bar` row (52px, 32px padding, `--outline-subdue` rule) + `.title-breadcrumb` (title/crumbs `--font-h3`; current crumb `--text-secondary`). Owns only layout + breadcrumb; trailing affordances reuse Tag + Button components. Cards live under the **Title Bar** group. |
| `toast.css` | Toast notification — `.toast-accessory` (18px validation glyph whose color carries status: Success `--text-positive` / Information `--text-link` / Warning `--text-error` / In-progress spinner) + `.toast` surface. `Description` / `Action button` toggle independently. Cards live under the **Toast** group. |
| `segmented-controls.css` | Segmented control — `.segmented` track wrapping `.segmented-toggle` segments. Cards live under the **Segmented Controls** group. |
| `batch-action-bar.css` | Batch action bar — `.batch-action-bar` floating surface + `.batch-action-bar-group` row; a pure composition of M (36) Buttons. Cards live under the **Batch Action Bar** group. |
| `progress-bar.css` | Progress bar — shared `.progress` pill track in two types: `.progress-pagination` (step/wizard) and `.progress-schedule` (value-toward-target). Cards live under the **Progress Bar** group. |
| `educational-nudge.css` | Educational nudge — `.edu-nudge` two-column promo panel with the signature `--gradient-educational-nudge` (purple→green) wash at 24% opacity over a `backdrop-filter: blur(12.5px)`, `--radius-lg` corners, 24px padding. Left: `.edu-nudge-media` thumbnail (`--radius-md`, 60px play). Right: `.edu-nudge-content` — opaque `--fill-inverted-more-highlight` icon chip, `--font-h3` `--text-highlight` title, 14px body, Primary + Secondary action Buttons. `hasIcon` / `Dismiss button` toggle the icon chip and top-right ✕. Cards live under the **Educational Nudge** group. |
| `banners.css` | Banner system — `.banner` full-width strip (leading 20px icon + flexible text column + optional secondary-Button action + 24px dismiss ✕). Six semantic Types set the `--fill-{family}-more-subdue` fill + icon color: Info, Monetize, Warning (**→ error/red family**), Success, Neutral, Security; title/description stay `--text-primary`. Security is the special type — neutral fill, an inline-gradient (purple→yellow) shield, an inline `--text-link` link, no title/action. `.banner--inline` rounds corners (Top is full-bleed square); `hasIcon`/`hasTitle?`/`hasDescription`/`Action button`/`Dismiss button` toggle slots. Cards live under the **Banners** group. |
| `onboarding.css` | Onboarding page template (composition) — `.onboarding` page (95px logo top-bar + centered 600px column on the app shell, no card) holding a Pagination Progress Bar → `--font-h2` title with `--outline-subdue` rule → field label (`--font-h3`) + description → a stack of `.selection-status` option cards → `.onboarding-footer`. `.selection-status` is the selectable card (`--radius-md`, 48px min-height, `--outline-subdue` → `--outline-more-highlight` when `.is-selected`, whole card is the hit target); `.selection-type` wraps a Radio / Checkbox / Text Field control (reused, not redrawn). Footer = ghost Tertiary Back (toggled by `hasBackButton?`) + Primary Next, both M. Cards live under the **Onboarding** group. |
| `guided-tour-tooltip.css` | Guided tour coach-mark — `.tour-tooltip` 340px popover (`--surface-elevated` composited over an opaque base, `--radius-md`, ambient `0 0 8px --black-200` via `filter: drop-shadow`) with a directional 8×16 arrow (`--tour-tooltip--right/left/up/down`) that shares the panel fill and points at the target. Holds a title row (`--font-h4` + 16px close ✕), body (`--font-body-sm-regular`), and a footer of `.dots` pagination (active `--fill-transparent-subdue` / inactive `--fill-inverted-base`) + a 28px Primary advance Button. Button label follows step state — Next / Done / Got it; `.dots` shown only when paginated. Cards live under the **Guided Tour Tooltip** group. |
| `modal.css` | Modal dialog — `.modal` centered overlay surface (`--surface-elevated` composited over an opaque base, `--outline-more-subdue` border, `--radius-md`, `--shadow`, 480px ref). 48px `.modal-header` (`--font-h4` title quieted to `--text-secondary` + 24px close ✕, hairline divider); `.modal-content` body (`--font-body-md-regular`) + footer at 16px padding/gap. Footer `.button-group` arranges M Buttons 16px apart, right-aligned, with three Actions layouts (Primary+Secondary+Destructive / Primary+Secondary / Primary) — the Destructive-Secondary "Delete" is pinned far left by a flex spacer (safety gap from the Primary confirm). Reuses Buttons. Cards live under the **Modal** group. |
| `pagination.css` | Pagination row — `.pagination` right-aligned bar pairing a read-only `.pagination-summary` (count `--icon-secondary` + total/range `--text-secondary`, `--font-body-xs-regular`, split by 10px `--outline-base` dividers via `.has-divider`) with a `.pagination-controls` cluster. Controls reuse Buttons: a 28px `.btn--secondary` "50 ⌄" items-per-page select + four square `.btn--secondary.btn--icon.btn--sm` nav buttons (« ‹ › »). `Property` (Default/First/Last) disables the inapplicable nav buttons via `.is-disabled` without reflow; `Summary`/`Number of items`/`Items per page`/`Shortcuts to first and last` toggle independently. Cards live under the **Pagination** group. |
| `timeline.css` | Timeline — `.timeline` vertical activity feed: an optional 60px comment-box Text Field (`hasCommentbox?`, send `--fill-button-disabled` until text) above a `.timeline-events` list. Each `.timeline-event` is an [16px icon · content] grid threaded by a 2px `--fill-transparent-subdue` line; icon kinds colour per event (AI/Puzzlebot = `--text-special` sparkle). Rich text mixes `.t-entity` (`--text-highlight` medium) / plain (`--text-primary`) / `.t-time` (`--text-secondary`). User comments render as elevated `.timeline-card`s on `--surface-moreElevated` with a 20px per-user Avatar (recoloured fill + black initials via `.timeline-avatar--*`), name, date, body. Reuses Text Field + Avatar. Cards live under the **Timeline** group. |
| `table.css` | Table — the most composite component, built bottom-up: `.td` cell (48px, `--space-md` padding, `--outline-more-subdue` bottom-divider; 14 content Types), `.branch` tree-connector glyph (Config 0–4: empty/│/├/└/─), `.table-row` (Header/Simple/Nested, Levels 1–5), and the assembled `.table` — a CSS grid whose rows are `display:contents` so columns align (consumer sets `grid-template-columns`). Nested rows draw their tree with `.branch` connectors *inside* the label cell so data columns stay aligned across depths; `hasSublevel` adds the expand chevron; row hover tints + reveals the drag handle. Cells reuse Checkbox (S) · Tag · Text Input (S) · Avatar (24) · Button · Switch · Brand — composed, never redrawn. Header `--font-table-header`/`--text-tertiary`, data `--font-table-body`/`--text-primary`. Cards live under the **Table** group. |
| `accordion.css` | Accordion — the **capstone composition**: `.accordion` section band (`--outline-subdue` bottom border, 16×24 padding, 24px block gaps) with an always-present `.accordion-header` (expand chevron + `--font-h4` title · Segmented Control · `.accordion-accessory` Action) and, when `data-state="expanded"`, a stacked `.accordion-content` of independently-toggled blocks: Text (+ Switch accessory) → `.accordion-form` key-value grid (12px label · TextInput-S value · `+` Button) → Table → Timeline. `has SubSection = Yes` nests a framed child `.accordion` recursively; collapsed = header only (chevron flipped). `.accordion-accessory` wraps a reused Switch / Outline Tag / Button unchanged. Pure assembly — owns only the band, header, form grid + accessory slot; composes Segmented Control · Button · Switch · Tag · Text Field · Avatar · Table · Timeline. Cards live under the **Accordion** group. |
| `side-nav.css` | Side Nav — the left navigation rail (composition layer): `.sidenav-item` rows (Main/Section/Sub/Spacer × Default/Hover/Active, with notification count chip · status Tag · gated crown · expand chevron that rotates with Expansion), `.sidenav-header` (Puzzle logo + collapse · company-switcher Text Field · Add/Review Button), `.sidenav-footer` (trial nudge + yellow Monetize "View plans" · Shortcuts search + ⌘K · user Avatar), and the assembled `.sidenav` (240px expanded; `data-collapsed="true"` narrows it to a 44px icon-only rail). Item labels use `--font-sidenav`; state fills transparent → `--fill-transparent-most-subdue` (hover) → `--fill-transparent-more-subdue` (active) with the label lifting to `--text-highlight`. Reuses Text Field · Button · Tag · Avatar — never redrawn. Cards live under the **Side Nav** group. |
| `preview/`   | One HTML card per concept, rendered in the Design System tab. |
| `uploads/`   | Source-of-truth markdown specs. |

## How it's organized

```
                ┌──────────────────────────────────────────────┐
component  ──▶  │ theme.css  (semantic tokens, mode-dependent) │  ──▶  colors.css  (primitives)
                └──────────────────────────────────────────────┘
```

1. **`colors.css`** defines primitives (`--green-500`, `--white-25`, `--neutral`, etc.). Hues anchor at `500`; the other 8 steps derive via `color-mix()`.
2. **`theme.css`** maps roles → primitives with two passes:
   - `:root, [data-theme="dark"] { … }` — dark (default)
   - `[data-theme="light"] { … }` — light
3. **Components** consume `theme.css` tokens only.

### Activation

Default is **dark**. Toggle by setting `data-theme="light"` on `<html>` (or any ancestor scope to recolor a subtree).

```html
<html data-theme="light"> <!-- everything below uses light mappings -->
```

## Theme contents

- **Surface** — `--surface-shell-base` (deepest app canvas), `--surface-panel-base` (panels, one step lifted), `--surface-elevated` (2.5% overlay), `--surface-moreElevated` (5% overlay — cards/popovers/modals). `--surface-base` is kept as a back-compat alias of shell base.
- **Text & icons (one shared set)** — 13 roles: `highlight`, `primary`, `secondary`, `tertiary`, `disabled`, `link`, `link-hover`, `positive`, `monetize`, `error`, `special`, `black`, `white`. `--text-*` is the source of truth; `--icon-*` forwards to it so the two never diverge. (`--text-warning`, `--text-on-error`, `--icon-button`, `--icon-button-disabled` are retained extras outside the shared set.)
- **Fill (semantic families)** — six families (`positive`, `info`, `error`, `warning`, `special`, `monetize`), each with **five** levels: `more-highlight`, `highlight`, `base`, `subdue`, `more-subdue`. Canonical names are `--fill-<family>-<level>` (e.g. `--fill-positive-base`). The neutral-overlay family is `--fill-transparent-*`; the theme-flipping ramp is `--fill-inverted-*`. Legacy `--accent-<family>-*` and bare `--fill-<level>` names remain as back-compat aliases.
- **Outline** — seven neutral steps from invisible hairline to solid ring, plus `--outline-positive`, `--outline-monetize`, `--outline-error`, `--outline-special`, `--outline-panel-base`, and `--outline-on-brand`.
- **Fill for Buttons** — `--fill-button-{variant}-{state}` map: `disabled`, and `{primary,secondary,tertiary,destructive,monetize,special}` × `{-default, -hover, -pressed}`. Composed from the Fill/Surface tokens (e.g. Primary default = `--fill-positive-base`). Legacy `--btn-fill-*` names remain as back-compat aliases.
- **Gradient** — five named mode-invariant `linear-gradient`s (`--gradient-educational-nudge`, `--gradient-purple-yellow`, `--gradient-purple-yellow-outline`, `--gradient-purple-green`, `--gradient-purple-green-outline`). `educational-nudge` reuses the `purple-green` stops at 24% opacity (apply at use site); the `-outline` variants are darker-stop counterparts for light-mode strokes.

### Neutral ramp

`colors.css` carries an explicit (hand-tuned, non-derived) **Neutral** ramp: `--neutral` (`#121221`, shell base), `--neutral-subdue` / `--neutral-900` (`#171629`, panel base, same value), and `--neutral-100/200/400/600/800`. Steps **300 / 500 / 700 are intentionally absent** — only the values the `--fill-inverted-*` ramp consumes are defined. Surface (panel/shell) and Fill/Inverted resolve through it.

### Naming reconciliation

The Figma references `Neutral/900` for the dark-theme surface base. In `colors.css` this value (`#121221`) is named `--neutral`. Wherever the Figma says `Neutral/900`, `theme.css` uses `var(--neutral)`.

## Rules

1. `colors.css` is the only place hex / rgba values may live.
2. Components reference **theme tokens only** — never scale primitives, never hard-coded values.
3. Add a new theme token whenever a value's correct resolution differs by mode. Don't solve mode contrast by hard-coding two values inside a component.
4. Maintain WCAG AA (≥ 4.5:1 normal text, ≥ 3:1 large text) in both themes.
5. Token names follow the Figma structure: `{category}-{role}` (e.g. `--icon-primary`) or `{category}-{family}-{level}` for accents (e.g. `--accent-positive-highlight`). Multi-word levels use kebab-case (`--outline-most-subdue`).
6. **Text & icons share one role set** — `--icon-*` forwards to `--text-*`. Don't give them divergent values; update the `--text-*` source of truth.

## Source

- `uploads/colors-updated.md`
- `uploads/theme-c4ecaa57.md`
- `uploads/size-a542e827.md` (latest size spec — 5 component heights)
- `uploads/radius-d26ec583.md` (latest radius spec)
- `uploads/spacing.md`
- `uploads/typography.md`
- `uploads/shadow.md`
- Figma: file `A1DzJn4K8yuW9oq5hTDFKG` — Button component-set (node 11188:54613) and Buttons demo page (node 13009:31734). Cached JSON in `uploads/figma-buttons.json`.

## Next steps

When you're ready, share:
- 🎨 Logo + brand assets (SVG ideally)
- 🧩 Figma for the main web app + a few dashboard screenshots
- 📐 Motion / shadow / elevation specs if you have them
- 🆕 Real Inter + JetBrains Mono `.woff2` files — currently loaded from Google Fonts as a stand-in.

…and I'll layer motion, components, and the dashboard UI kit on top.
