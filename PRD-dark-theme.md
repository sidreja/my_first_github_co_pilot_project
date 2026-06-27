# PRD: Dark Theme for Memory Game

## Summary

Add a user-selectable dark theme to the Memory Game to improve usability in low-light environments, reduce eye strain, and match users' system preferences. The feature includes a UI theme toggle, persistent preference storage, accessible color choices, and an optional automatic follow-system preference mode.

## Goals

- Provide a visually consistent dark mode that preserves current UI layout and functionality.
- Respect user preference by persisting the selected theme across sessions.
- Follow system color-scheme by default (prefers-color-scheme: dark) with an explicit toggle to override.
- Maintain accessibility: color contrast >= WCAG AA for text and important UI controls.

## Non-Goals

- Redesigning game layout or changing gameplay mechanics.
- Adding theming for user-uploaded assets (images/sounds) beyond colors.

## Users & Personas

- Casual players who play in low-light conditions.
- Accessibility-minded users needing higher-contrast UI.

## User Stories

1. As a player, I can toggle between Light and Dark theme so the game is easier to view in different lighting.
2. As a returning player, my theme choice persists so I don't reconfigure it every visit.
3. As a new user, the game follows my OS theme by default so no manual action is required.

## Acceptance Criteria

- UI provides a visible theme toggle (button) in the header or controls area.
- Theme toggle is keyboard-focusable and announces current state to assistive tech (aria-pressed or aria-checked).
- Theme preference is stored in `localStorage` and applied on page load.
- If no user preference, the site follows `prefers-color-scheme` media query.
- All textual elements and controls meet WCAG AA contrast ratios in both themes.
- Automated and manual tests verify the theme switch does not break game logic (flipping, timer, modal, scores list).

## Design & Visuals

- Use CSS custom properties (variables) for all colors in `:root` and override them under a `.dark` class or `[data-theme="dark"]` on the `body`.
- Primary variables to include: `--background-color`, `--card-back`, `--card-front`, `--text-color`, `--primary-color`, `--success-color`.
- Dark theme suggestions (example):
  - `--background-color: #121212`
  - `--card-back: #1f2937`
  - `--card-front: #0f1724` (cards face)
  - `--text-color: #e5e7eb`
  - `--primary-color: #3b82f6`

## Implementation Plan

1. Add a theme toggle button to the `.header` or `.controls` area with an accessible label (e.g., `Toggle theme`).
2. Add CSS for dark theme variables under `body[data-theme="dark"] { ... }` or `.dark { ... }`.
3. Add JS helpers:
   - `getPreferredTheme()` reads `localStorage` or falls back to `window.matchMedia('(prefers-color-scheme: dark)')`.
   - `applyTheme(theme)` sets `document.body.dataset.theme = theme` (or toggles class) and updates the toggle state.
   - `saveTheme(theme)` persists to `localStorage`.
4. On page load, call `applyTheme(getPreferredTheme())` before rendering the grid to avoid a flash of incorrect theme.
5. Ensure the toggle updates ARIA attributes (`aria-pressed` / `aria-label`) and is keyboard operable.

## Accessibility

- Ensure color contrast meets WCAG AA for normal text and UI controls.
- Provide `aria-pressed` or `aria-checked` on the toggle. Example: `<button aria-pressed="false" aria-label="Toggle dark theme">🌙</button>`.
- Ensure focus outlines are visible in dark mode.

## Testing

- Manual tests: toggle theme, refresh page, verify persisted choice and system-default behavior.
- Automated tests (if any): unit test `getPreferredTheme()` and `applyTheme()` behavior. Visual regression: snapshot of main screens in both themes.
- Cross-browser: ensure `prefers-color-scheme` and `dataset` behavior work on supported browsers.

## Rollout & Metrics

- Rollout: Ship as part of next minor release.
- Metrics to track (optional): theme toggle usage, percentage of users on dark vs light (anonymous), session length by theme.

## Timeline

- PRD approval: 1 day
- Implementation & unit tests: 1–2 days
- Accessibility & visual QA: 0.5–1 day
- Release: next scheduled deploy

## Risks & Mitigations

- Risk: Low-contrast colors in dark mode impair readability — Mitigation: run contrast checks and manual accessibility review.
- Risk: Flash of incorrect theme on load — Mitigation: apply persisted theme synchronously on DOMContentLoaded or inline small script in `<head>`.

## Notes for Developers

- Prefer `data-theme` on `body` instead of toggling many classes.
- Keep color variables centralized at the top of `memory-game.html` CSS for easy maintenance.

---

File created: PRD for adding dark theme support to the Memory Game.
