---
name: frontend-polish
description: Polish an existing Orbit screen or component for visual consistency, responsiveness, accessibility, and interaction quality. Use for /frontend-polish and for requests to improve the UI/UX or feel of an existing interface.
---

# Frontend Polish

Refine the specified Orbit interface (Inertia.js + React/TypeScript + Tailwind) within the existing design system. Make changes that help users complete their current tasks more easily.

## Boundaries

- Keep the product's current style, features, and data semantics. Do not redesign the whole application.
- Edit the specified page or component and the frontend pieces it strictly needs. Do not expand the scope to other modules.
- Do not change controllers, routes, Inertia prop shapes, the database, business rules, Policies, or permissions. Work with the props and contracts that already exist.
- Do not add dependencies, a new component library, or a new icon set without a separate request. Icons come from `lucide-react` via `Components/Atoms/Icon` (a new icon name goes into `resources/js/utils/iconRegistry.ts`; never import from the `lucide-react` barrel as a value); overlays use the existing `Modal`/`ModalContext` and `Dropdown` (`useFloatingDropdown`) patterns.
- Do not implement actions the backend does not support. Never show fake success or fake progress.
- Do not create commits, PRs, or publish anything unless the user already asked for it. When they do, use the `commit` and `create-pr` skills.
- Preserve the user's existing changes and follow `CLAUDE.md`.

## Process

1. Read `CLAUDE.md`, check the Git state, and identify the target page (`resources/js/Pages/**`) or component (`resources/js/Components/{Atoms,Molecules,Organisms}/**`). If no target is given, use the unambiguous context of the current task; otherwise ask for one.
2. Review the components, styles, CSS variables in `resources/css/global.css`, existing states, and similar screens. Check where a shared component is used (`rg "<ComponentName"`) so a change does not break other views.
3. If you have access to the running app (`composer dev` on :8000 or `make up`) and browser tools, look at the screen before changing it. Record a baseline and try the main interaction. Never claim a visual audit based on code alone.
4. Pick concrete problems in scope: usability obstacles, accessibility, and inconsistent states first, visual details second. Briefly describe the planned fixes, then implement them within the request.
5. Make small changes using existing components, `cva` variants, `cn()` from `@/utils/cn`, and CSS variables. Avoid editing `global.css` when the fix can be scoped to the view. Anything new a user can read goes through `t()` with keys added to both `lang/en` and `lang/pl`, and a new or changed component keeps its colocated test and `*.stories.tsx` in step.
6. Verify the result visually and functionally if tools allow. Review the diff and run the relevant project checks.

## Areas to check

Check only what applies to the target interface.

### Visual consistency

- Keep the product's spacing rhythm, type hierarchy, colors, icon sizes, and button patterns. Prefer existing Atoms (`Button`, `IconButton`, `Badge`, `Input`, `SegmentedControl`, `ToggleSwitch`, …) over ad-hoc markup, and reuse before building:
  - choosing from a list: `Dropdown` (variants `select`, `multiselect`, `menu`, `panel`); a short exclusive list that fits on a line can be chips (look for an existing chips component such as `ChoiceChips` before writing one); never a native `<select>` styled by hand;
  - a date: the `Calendar` overlay (see `DatePicker` in `IssuePropertyPickers`, or a `DateField` component if the codebase has one), never a native `<input type="date">`, whose popup ignores the theme;
  - a tooltip: the shared look (`BADGE_TOOLTIP_LOOK` and the `Badge` `tooltip` prop, shown on hover and keyboard focus) instead of a native `title`. A native `title` is a mouse-only fallback (it never appears on keyboard focus), so for text truncated inside a dense list where a positioned tooltip would be clipped, also make the full value reachable another way: the shared tooltip on a focusable parent, the full text in a detail panel on selection, or a disclosure;
  - folding: `Collapse`; a panel that grows and shrinks with its content: an existing height-animating wrapper such as `AutoHeight` where present; settings screens: `SettingsPanel` with an `id` and `collapsedSummary` inside `SettingsLayout`.
- Fix alignment, label readability, and long-content behavior. Provide access to the full text when it is truncated (the shared tooltip look, or a `title` backed by a keyboard-reachable way to read the value, as above).
- Check both themes: Orbit supports dark and light via `data-theme` (`ThemeContext`) and the user-selectable accent (`AccentContext`). Use the CSS variables, written in the Tailwind 4 shorthand the codebase uses (`bg-(--bg-color)`, `text-(--text-gray-color)`, `border-(--border-color)`, `bg-(--accent-color)`, …), instead of hardcoded colors. Check what you build against the accent color the user picked, not only the default.
- Do not add decorations, gradients, or animations purely for effect. A gradient is acceptable only when it carries information, such as a fade at the edge of a scroller that tells the user there is more (do that with `mask-image`, which works on any background). Decorative gradient backgrounds on cards and headers are not.
- Animation uses the shared tokens in `resources/js/utils/motion.ts` (`EASE`, `DURATION`, `SPRING`, `riseIn`, `rowIn`, `staggerParent`, `liftProps`), not new numbers, and the existing building blocks (`RowReveal`, `Reveal`, `AnimatedNumber`, `SelectionHighlight` for a highlight that glides between choices). A selected card that lifts on hover must not also carry a CSS `transition-all`/`translate` that fights the inline transform.

### States and messages

- Check loading, empty, error, success, and disabled states using existing signals (Inertia `processing`, `errors`, `AlertContext`).
- Fit the empty state to the situation: "no data yet" and "no results for these filters" must be distinguishable. Reuse `EmptyStateCard` where it fits.
- Keep entered data after an error (Inertia `useForm` keeps it by default — do not reset it). Show the cause and an available next action when the contract allows it.
- Limit layout shift while loading. Prevent double submission of an in-flight action (e.g. disable on `processing`).
- Do not introduce optimistic updates without a supported error path and state rollback. Remember mutations redirect back and Inertia re-renders with fresh props.

### Interactions and accessibility

- Check hover, focus-visible, active, and disabled. Never convey information only through color or hover.
- Use semantic elements, accessible names, form labels (`FormField`), and correct error associations (`aria-describedby`, `aria-invalid`).
- Keep a logical Tab order and keyboard support. For dialogs, check focus entry, focus trapping, Escape, and focus return to the trigger, following the existing `Modal`/`ModalContext` pattern.
- Never remove a visible focus indicator: use `FOCUS_RING` from `@/utils/focusRing`, or `FOCUS_RING_INSET` for full-width rows and headers inside clipped panels where an outside ring would be cut. Avoid conflicts with the shortcuts registered as commands (`useCommands()`, `useGlobalCommands`; see `ShortcutHelpModal` and the command palette on `mod+k` for the current list).
- Check contrast in both themes and comfortable click/touch targets.
- Respect `prefers-reduced-motion` and the user's own animation setting: framer-motion screens sit under `<MotionConfig reducedMotion="user">` and the global switch in `utils/motionPreference.ts` makes every `motion` element jump to its end state, so do not hand-roll `setTimeout` animations. Keep animations short and never delay the action.

### Layout pitfalls seen in this codebase

Check these first; each one has already shipped a bug.

- **A control squeezed by a long label.** A `ToggleSwitch`, icon or badge beside text in a flex row shrinks when the text is long, so switches stop lining up. Controls that must keep their size are `shrink-0`.
- **Truncation that does not truncate.** `truncate` only works when every flex ancestor can shrink: `min-w-0` on the containers, `w-full min-w-0` on a button that holds the text, and `truncate` on the text itself. Without the chain the text runs under the edge instead of ending in an ellipsis.
- **An avatar ring taller than the avatar.** An `inline-flex` child inside a block parent sits on the text baseline and leaves a gap below it, so a ring or border drawn on the parent becomes an oval. Make the ring wrapper `flex` (or the child `align-middle`).
- **Headers with several controls.** A header row with a title, a count, a bar and two buttons overflows narrow cards. Lay it out in two deliberate lines with a container query (`@container` on the card, `@md:` on the children) instead of `flex-wrap`, which strands items alone on the right.
- **Clipped overlays.** A tooltip or popup inside an `overflow-x-auto` or `overflow-hidden` ancestor is cut off. Keep it inside the scroll area, flip its side near the edge, or portal it.
- **Measured heights.** An animated height wrapper must include its own padding in the measured size, or the last pixels of the content are clipped (see `AutoHeight` where present).
- **Scrollers.** A horizontal scroller needs a visible cue: edge fade, arrow buttons that appear only toward hidden content, and scroll snapping when the content is made of columns or cards.

### Responsiveness and performance

- Check narrow and wide viewports and text zoom. For a full breakpoint matrix (360 to 1440, zoom, touch), use the `responsive-check` skill. Match breakpoints to the layout's existing Tailwind breakpoints and `Sidebar` behavior, and prefer container queries for components that live in panels and modals of varying width.
- Check overflow, long project/issue/label names, many items (boards, tables, member lists), and that important actions are reachable without hover.
- Avoid extra network requests (e.g. unnecessary `router.reload`), expensive effects, and unjustified memoization. Base optimization on a concrete problem.

## Verification

- Check the main user path, keyboard use, relevant states, both themes, and screen sizes.
- Review the other usages of a shared component if the fix can affect them.
- Run `npx tsc --noEmit`, the bare `npx oxlint resources/js` (`npm run lint` rewrites files), `npx oxfmt --check <changed files>` (fix with `npx oxfmt <changed files>`, not over a whole directory), the relevant Vitest tests (`npx vitest run <path>`), and `npx vitest run resources/js/stories` when a component with stories changed, or `make type-check`, `make test-js`, `make test-stories` in Docker. Keep the frontend coverage gate in `vite.config.js` in mind.
- Add or update a colocated `*.test.tsx` (Testing Library) only for a meaningful interaction change; do not write tests that copy CSS values.
- If no browser is available or the app does not run, do the code-level verification you can and clearly state that visual verification was not done. Never claim the screen looks correct.

## Final report

List the most important fixes and how they affect using the screen, the changed files, the checks you ran, and limitations. Include a before/after comparison only if you actually captured one. Report problems that need backend work or a larger design effort separately.
