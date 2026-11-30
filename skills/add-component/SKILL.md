---
name: add-component
description: Add a new React component, hook or util to the Orbit frontend the way the codebase expects (atomic design folder, translations in both languages, colocated Vitest test and Storybook story, icon registry, shared motion and focus tokens). Use for /add-component and whenever the user asks to build a new UI component, widget, panel or hook.
---

# Add component

Build a new piece of Orbit UI (Inertia.js + React/TypeScript + Tailwind 4) so that it arrives complete: the component, its texts in both languages, its test, its story, and its place in the atomic-design tree. Most review feedback on new components is about the parts people forget, so this skill is a checklist as much as a procedure.

## Boundaries

- Build what the user asked for. Do not redesign neighbouring components, and do not change controllers, routes, Inertia prop shapes or the database unless the request needs it (if it does, say so and ask).
- Do not add dependencies, a UI library or an icon set. Use what the project has.
- Do not commit, push or open a PR unless asked; the `commit` and `create-pr` skills do that.
- Preserve the user's uncommitted changes and follow `CLAUDE.md`.

## Step 1: decide where it lives, and look for an existing one

1. Read `CLAUDE.md` (Frontend, Styling, Storybook and Conventions sections).
2. Search before you build: `ls resources/js/Components/{Atoms,Molecules,Organisms}` and `rg -l "<similar word>" resources/js/Components`. Many needs are already covered: `Dropdown` (select, multiselect, menu, panel), `SegmentedControl`, `ToggleSwitch`, `Modal`, `Collapse`, `Badge` and its tooltip look, `Calendar` for dates, `Pagination`, `RowReveal`, `AnimatedNumber`, `EmptyStateCard`, `FormField`. Reuse or extend; do not duplicate.
3. Pick the layer. Atoms are single-purpose and depend on nothing in `Components/`. Molecules compose atoms. Organisms compose molecules (and own hooks and data wiring). A lower layer never imports a higher one. A page (`resources/js/Pages/**`) only composes and feeds props.
4. Each component has its own folder named after it:

   ```text
   resources/js/Components/Molecules/ThingPicker/
     ThingPicker.tsx
     ThingPicker.test.tsx
     ThingPicker.stories.tsx
   ```

   A hook goes in `resources/js/hooks/useThing.ts` with `useThing.test.ts(x)`, a pure helper in `resources/js/utils/thing.ts` with its test, and a domain type shared by several files in `resources/js/types/`. A type used by one component stays in its file.

## Step 2: write the component

- Props: a typed `interface`, default export, functional component. Keep state local unless the parent must own it.
- Styling: Tailwind with the CSS-variable shorthand the codebase uses (`bg-(--bg-color)`, `text-(--text-gray-color)`, `border-(--border-color)`, `bg-(--accent-color)`), merged with `cn()` from `@/utils/cn`, variants with `cva`. No hardcoded colors; the app has dark and light themes and a user-picked accent, so check both.
- Icons: the `Icon` atom with a lucide name. A name used by a component belongs in `resources/js/utils/iconRegistry.ts`; never import from the `lucide-react` barrel as a value (`import type { icons }` is fine for the name type).
- Motion: tokens from `resources/js/utils/motion.ts` (`EASE`, `DURATION`, `SPRING`, `riseIn`, `rowIn`, `staggerParent`, `liftProps`) and existing helpers (`RowReveal`, `Reveal`, `SelectionHighlight`), never new magic numbers. Framer Motion screens sit under `MotionConfig reducedMotion="user"` and the global animation switch, so no hand-rolled timers.
- Accessibility: real elements (`button`, not a clickable `div`), accessible names, `aria-expanded`/`aria-pressed`/`role` where the pattern needs them, visible focus with `FOCUS_RING` (or `FOCUS_RING_INSET` in clipped panels) from `@/utils/focusRing`, nothing conveyed by color alone, every action reachable without hover.
- Layout: the layout pitfalls in the `frontend-polish` skill apply (shrinking controls need `shrink-0`, truncation needs a `min-w-0` chain, overlays inside scrollers get clipped, `inline-flex` children in block parents leave baseline gaps). Components in panels and modals should use container queries rather than viewport breakpoints.
- Dates are picked with the `Calendar` overlay, never a native date input; tooltips use the shared tooltip look, not a native `title`.
- Data: a component reads Inertia props handed down by a page; it does not invent endpoints. Requests that do exist go through `axios` (mocked in tests and stories) or Inertia's `router`.

## Step 3: texts in both languages

Every visible string (labels, placeholders, `aria-label`, titles, empty states, toasts) is a translation: `const { t, tChoice } = useLaravelReactI18n();` with keys from `lang/en/<snake_case_component>.php` and `lang/pl/<snake_case_component>.php`, the same keys in both. `t` is never called at module scope and constants hold keys, not text. Follow the `add-translations` skill (or `documentation/en/i18n/02-add-translation-files.md`) for naming, placeholders and plurals.

## Step 4: the test

A colocated `*.test.tsx` with Testing Library and `@testing-library/user-event`:

- Assert behaviour a user can observe or do (what is shown, what a click calls, what becomes disabled), not CSS classes. A class assertion is acceptable only when the class is the fix and nothing else is observable in jsdom, and then only that one.
- Vitest answers `t()` from `lang/en/*.php`, so assertions use the English text.
- `resources/js/tests/setup.ts` turns animations off (`MotionGlobalConfig.skipAnimations`). jsdom has no layout, `ResizeObserver`, `scrollIntoView` or `Range` rects; stub what you need in the test (or add a polyfill to `setup.ts` if many tests need it).
- Mock modules the component reaches for (`@/hooks/...`, `@inertiajs/react`, `axios`, a child component) with `vi.mock`, the way neighbouring tests do. A component that calls `useAlert()` needs an `AlertProvider` or a mock of `@/context/AlertContext`.
- Cover the states: default, empty, loading, error, disabled, and each callback.

## Step 5: the story

`<Name>.stories.tsx` next to the component (`title: 'Atoms|Molecules|Organisms/Name'`), written like `documentation/en/storybook/01-write-a-story.md`: a `meta` with `satisfies Meta<typeof Name>`, `fn()` for callbacks, one story per meaningful state, and a `play` function for an interaction (`userEvent`, `within(canvasElement)`, `expect` from `storybook/test`). Shared sample data comes from `resources/js/stories/fixtures.ts`; page props go in `parameters.inertia`, mocked HTTP in `parameters.network`. A story that needs state renders a small named component (a hook inside an anonymous `render` function is a lint error). Every story also runs as a Vitest test, so it must pass without a browser.

## Step 6: wire it in and check the neighbours

1. Use the component in its parent or page.
2. Run the **parent's** tests too. A new child that needs a provider (`AlertProvider`, `CommandProvider`, Inertia page props) breaks every existing test that renders the parent. Fix that the way the neighbours do: `vi.mock` the new child in the parent's test file and assert that it is rendered with the right props.
3. If the component introduces a genuinely new extension point, the `CLAUDE.md` documentation rule applies (an en and a pl guide); offer the `document-feature` skill.

## Step 7: verify

Run, in this order, and read the output:

```bash
npx tsc --noEmit
npx oxlint resources/js
npx oxfmt --check <changed files>        # fix with: npx oxfmt <changed files>
npx vitest run <component folder> <parent folder> resources/js/tests/translations.test.ts
npx vitest run resources/js/stories
npm run knip                             # no new unused exports from your files
```

Format only the files you changed: oxfmt pointed at a directory reformats files you never touched. The coverage gate (80% statements/functions/lines, 75% branches, `vite.config.js`) is a floor, so cover the component's branches rather than relying on the gate. In Docker the equivalents are `make type-check`, `make test-js`, `make test-stories`.

If you can run the app (`composer dev` or `make up`) and have browser tools, look at the component in both themes and at narrow and wide widths, and say so. If you cannot, say that no visual check was done; never claim it looks right.

## Final report

List the files created and changed (component, test, story, both lang files, registry entry, parent), what each state of the component does, the checks you ran with results, and anything not verified (visual check, real data, touch).
