# Oficjalne skille

Orbit Skills dostarcza celowo mały katalog sprawdzonych skillów. Każda pozycja katalogu ma odpowiadający jej katalog w `skills/` i jest walidowana przed rozpoczęciem instalacji, aktualizacji, usuwania, podglądu lub wyświetlenia informacji.

## Przewodniki

1. [Dodawanie oficjalnego skilla](01-adding-an-official-skill.md)
2. [Korzystanie z CLI i menu interaktywnego](02-using-orbit-skills.md)
3. [Utrzymywanie aktualności skillów](03-keeping-skills-current.md)

## Katalog

Autorytatywną listą jest `orbit-skills list`; ta tabela to podsumowanie.

| Skill | Do czego służy |
| --- | --- |
| `review` | Przegląda zmiany i zgłasza potwierdzone błędy bez edytowania kodu. |
| `fix-review` | Naprawia uwagi z review pojedynczo, każdą z testem regresji. |
| `frontend-polish` | Dopracowuje istniejący ekran pod kątem spójności, dostępności i wrażenia z użycia. |
| `responsive-check` | Audytuje lub naprawia układ dla różnych szerokości, powiększenia i dotyku. |
| `add-component` | Buduje komponent, hook lub util z tekstami, testem i story. |
| `add-translations` | Dodaje, naprawia lub audytuje teksty UI po angielsku i polsku. |
| `add-migration` | Dodaje bezpieczną migrację schematu, danych lub uprawnień. |
| `extend-orbit` | Dodaje nową instancję udokumentowanego punktu rozszerzania. |
| `document-feature` | Pisze przewodnik dla deweloperów po angielsku i polsku dla funkcji. |
| `cleanup` | Usuwa zweryfikowany martwy kod za pomocą knip, bez zmiany zachowania. |
| `commit` | Dzieli zmiany na małe commity Conventional Commits. |
| `create-pr` | Uruchamia lokalnie bramkę CI, potem otwiera wypełniony pull request. |
| `sync-branch` | Bezpiecznie rebase'uje gałąź na najnowszy master. |
| `merge-pr` | Scala zielony pull request i potwierdza wynik. |
| `fix-ci` | Diagnozuje i naprawia nieprzechodzące CI na podstawie prawdziwych logów. |
| `deps-update` | Wprowadza aktualizacje zależności po lekturze changelogów i uruchomieniu CI. |
