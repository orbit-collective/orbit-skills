# Utrzymywanie aktualności skillów

Większość skillów Orbit opisuje repozytorium aplikacji Orbit: jej zadania CI, skrypty i konwencje. Gdy to repozytorium się zmienia, a skille nie, podają z pewnością siebie błędne instrukcje (skill, który kazał uruchamiać ESLint po przejściu projektu na oxlint, albo tabela pięciu zadań CI, gdy jest ich sześć). Ten przewodnik to procedura odświeżania.

## Gdzie leży każdy fakt

Skill powinien wskazywać źródło prawdy i zawierać tylko to, co trudno odtworzyć samodzielnie. Gdy skill i źródło się różnią, sprawdź źródło.

| Skill podaje | Źródło prawdy w repozytorium aplikacji Orbit |
| --- | --- |
| Jakie zadania CI istnieją i co uruchamiają | `.github/workflows/ci.yml`, lista `needs:` zadania `ci-status` |
| Polecenia lintu, formatowania, nieużywanego kodu, testów i buildu | skrypty w `package.json`, `.oxlintrc.json`, `.oxfmtrc.json`, `knip.json` |
| Cele Dockera (`make ...`) | `Makefile` |
| Sprawdzenia backendu i próg pokrycia | skrypty w `composer.json`, `phpunit.xml`, `tests/Pest.php` |
| Architektura i konwencje | `CLAUDE.md` (sekcja Conventions zmienia się najczęściej) |
| Format commitów i pull requestów | `.github/git-commit-instructions.md`, `.github/pull_request_template.md` |
| Działanie Dependabota i prefiksy commitów | `.github/dependabot.yml` |
| Jakie przewodniki rozszerzania istnieją | `documentation/en/README.md` i `README.md` każdej kategorii |
| Zasady komponentów, tłumaczeń i stories | `documentation/en/storybook/`, `documentation/en/i18n/` |
| Metody scalania repozytorium | `gh repo view --json mergeCommitAllowed,squashMergeAllowed,rebaseMergeAllowed` |

## Procedura

1. **Zobacz, co się zmieniło.** W kopii aplikacji Orbit wypisz zmiany w powyższych plikach od ostatniego odświeżenia (`git log --since=<data> --oneline -- .github/workflows package.json Makefile composer.json CLAUDE.md .github`) i przeczytaj diff `CLAUDE.md`.
2. **Wyszukaj nieaktualne nazwy.** Z tego repozytorium:

   ```bash
   rg -n -i "eslint|prettier|headlessui|ShortcutContext|legacy-peer-deps|tailwind\.config|five jobs|all five|bg-\[var" skills/
   ```

   Rozszerz wzorzec o to, co poprzedni krok wykazał jako usunięte lub przemianowane. Trafienie nie zawsze oznacza błąd (skill może pisać, że coś już nie istnieje), więc przeczytaj każde.
3. **Sprawdź polecenia, do których się odwołujesz.** Każde polecenie w skillu powinno istnieć: `rg -n '"<skrypt>"' package.json`, `rg -n '^<cel>:' Makefile`. Skill nie może wymieniać skryptu, którego repozytorium nie ma.
4. **Zmień skill, potem katalog.** Nowy lub przemianowany skill trafia też do tabeli w `documentation/pl/skills/README.md` i jej angielskim odpowiedniku. `description` we frontmatter `SKILL.md` musi być identyczny co do znaku z opisem w `src/skills/catalog.ts`, inaczej `npm run validate:catalog` zakończy się błędem. Zmieniaj oba w jednym commicie.
5. **Zweryfikuj.**

   ```bash
   npm run typecheck
   npm test
   npm run validate:catalog
   npm run check:package
   ```

6. **Commituj według celu**, jeden skill na commit, z komunikatem `fix(skill): ...` dla poprawek i `feat(skill): ...` dla nowego skilla. release-please czyta te komunikaty.

## Zasady pisania, które chronią skille przed dezaktualizacją

- Przy każdej tabeli zadań napisz „przeczytaj `ci.yml`, lista `needs:` jest rozstrzygająca”, żeby czytelnik ufał plikowi, a nie tabeli.
- Nazywaj konwencje, nie ich historię. Skill mówi, co jest prawdą teraz; „dodane po pierwszej wersji” należy do changeloga.
- Wolisz odwołanie do `CLAUDE.md` lub przewodnika niż kopiowanie długiej reguły. Kopiuj tylko krótki podzbiór powodujący najdroższe błędy i zaznacz, że przy konflikcie wygrywa `CLAUDE.md`.
- Nie wpisuj na stałe wersji, które się zmieniają (numer Node lub PHP w skillu przestaje być aktualny w ciągu miesiąca). Wskaż, gdzie je przeczytać.
- Wspominaj komponent lub plik tylko wtedy, gdy istnieje na domyślnej gałęzi repozytorium Orbit. O czymś, czego tam jeszcze może nie być, napisz „jeśli istnieje”.
- Niebezpieczne polecenia trzymaj poza główną ścieżką i podaj zabezpieczenie obok nich (`migrate:fresh`, `--admin`, `git reset --hard`, formatery uruchamiane na całych katalogach).
