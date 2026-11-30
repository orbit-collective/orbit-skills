---
name: add-translations
description: Add, fix or audit Orbit UI translations (English and Polish language files, keys, placeholders, plurals), including finding hardcoded or untranslated texts and missing permission or catalog labels. Use for /add-translations and whenever the user reports English text in the Polish UI, asks to translate something, or wants a text moved into the language files.
---

# Add translations

Every text a user can read in Orbit is a translation key resolved by `laravel-react-i18n`, with the same keys in `lang/en/` and `lang/pl/`. This skill covers three jobs: giving new UI its texts, fixing a text that shows up in the wrong language, and auditing a scope for hardcoded strings. The long reference is `documentation/en/i18n/` (read `02-add-translation-files.md` first if you have not); this skill is the working procedure.

## Boundaries

- Touch only the texts in scope. Do not rename existing keys, reword texts that are not part of the request, or reorganise lang files.
- Never translate user data (project, issue, label, status, priority and role names), values the server sends as ids or enums, brand names (Orbit, GitHub, Jira, Discord, Slack) or keyboard key names.
- Do not edit the framework files (`auth.php`, `pagination.php`, `passwords.php`, `validation.php`) for UI texts.
- Do not commit, push or open a PR unless asked. Preserve the user's uncommitted changes.

## How it works (the parts that cause mistakes)

- One PHP array file per component, page, hook or util, in snake_case, named the same in `lang/en/` and `lang/pl/`: `comment_form.php`, `page_labels.php` (a page), `hook_roles_management.php` (a hook), `util_due_date.php` (a util); sibling components may share one file with nested sections (`account_settings.php`). The file name is the first part of every key (`comment_form.placeholder`). `common.php` holds generic words.
- The Vite plugin reads the files with a small PHP array parser, so only string literals and nested arrays are allowed: no concatenation, constants, `sprintf`, `__()` or other calls. Escape `'` inside single quotes as `\'`. Placeholders are `:name` and must match in both languages. The flattened `lang/php_*.json` files are generated and git-ignored: never edit or commit them.
- Plurals: English `one|other`, Polish `one|few|many`, read with `tChoice(key, count)`; never write ranges (`{1}`, `[2,4]`), because they override the language's own plural rule.
- `t` comes from `useLaravelReactI18n()` and is never called at module scope. A constant that lists options stores the key and the component translates it at render. A pure helper in `utils/` takes an optional `t` and falls back to English, or returns a key for the caller to translate. A sentence with a link or `<kbd>` inside is split per sentence order of the language, or uses one key with a placeholder, so Polish can reorder words.
- A key that does not exist is shown as the key itself. That is the symptom of "a raw `projects.labels.view` appears in the UI", and a label built without metadata falls back to a humanised English word (a permission without an entry showed up as a bare "Create").
- Dates and numbers use `intlLocale(currentLocale())` from `utils/time.ts`.
- Server flash messages written by controllers are English literals and are not translated yet; changing that is a separate task (`__('flash.key')` plus keys in `lang/<locale>/`).

## Job A: texts for new or changed UI

1. Choose the file name from the table above and create both files with identical keys.
2. Write natural Polish, not a literal word-for-word copy. Before choosing a word, grep the existing Polish files for the term so the vocabulary stays consistent (`rg -i "zgłoszen" lang/pl | head`): issues are "zgłoszenia", labels "etykiety", members "członkowie", roles "role", permissions "uprawnienia", priorities "priorytety", issue types "typy zgłoszeń", workflows "przepływy pracy", and permission names follow "Wyświetlanie / Tworzenie / Edycja / Usuwanie ...". Keep the register of the neighbouring texts (imperative buttons, no exclamation marks unless the English has one).
3. Use the keys: `t('file.key')`, `t('file.key', { name })`, `tChoice('file.count', n)`. Replace every literal, including `placeholder`, `aria-label`, `title`, `alt`, empty states, error and success toasts and `Intl` formatting.
4. Add dynamic keys (``t(`file.${x}`)``) by hand for every possible value: the parity test cannot see them.

## Job B: "this text is in English in the Polish UI"

1. Find where the text comes from. Search for the English string in `resources/js`, `lang/en`, `app/` and `lang/pl`:

   - not in `lang/en` and found in a component: a hardcoded literal (Job A);
   - in `lang/en` but missing from `lang/pl`: add the Polish key (parity should have caught it, so check that the test ran);
   - a key printed raw: the key is missing in both files, or a dynamic key lacks an entry;
   - built from a metadata map or a server catalog (`utils/permissions.ts` with `lang/*/util_permissions.php`, `utils/dashboardCatalogText.ts`, `utils/automationMeta.ts`): the map has no entry for the new case, so it falls back to English. Add the map entry and both language entries; a new permission, widget or trigger is only finished when its texts are;
   - text from the server (a flash message, a validation message, a notification body): decide with the user whether to translate it (it is not covered by the frontend files).
2. Fix the cause, not the symptom. Do not paper over a missing metadata entry by translating the fallback.

## Job C: audit a scope for hardcoded strings

Run these over the scope (they exclude tests and stories; expect brand names, SVG `<title>`, example URLs and English fallback maps as false positives, and judge each hit):

```bash
rg -n -g '*.tsx' -g '!*.test.*' -g '!*.stories.*' '\b(placeholder|aria-label|title|alt|label)="[A-Za-z]' <scope>
rg -n -g '*.tsx' -g '!*.test.*' -g '!*.stories.*' '>\s*[A-Z][a-z]+( [A-Za-z]+)*\s*</' <scope>
rg -n -g '*.ts' -g '*.tsx' -g '!*.test.*' -g '!*.stories.*' "^\s*(label|title|description|placeholder): '[A-Z]" <scope>
rg -n -g '*.ts' -g '*.tsx' -g '!*.test.*' "addAlert\(\s*['\"\`]" <scope>
```

Report each real finding with its file and line; fix the ones in scope with Job A. Do not "fix" a fallback map that a caller translates with `t`.

## Verify

```bash
npx vitest run resources/js/tests/translations.test.ts
npx vitest run <changed components' folders>
npx tsc --noEmit
npx oxlint resources/js
npx oxfmt --check <changed files>
```

`translations.test.ts` fails when `en` and `pl` differ in keys or `:placeholders`, when a text is empty, when a plural uses a range, or when a literal `t('file.key')` has no key. Component tests keep asserting the English text, because Vitest answers `t()` from `lang/en/*.php`. Format only the files you changed (`oxfmt` pointed at `lang/` or a whole directory rewrites unrelated files). If you can run the app, switch the language to Polish and look at the screen, and say so; otherwise say that no visual check was done. Polish texts are usually longer than English ones, so look for truncation and wrapping in buttons, tabs and table headers.

## Final report

List the files and keys added or changed in both languages, what was fixed or found in the audit and what was left out of scope (with the reason), the checks you ran with results, and any server-side texts that still come out in English.
