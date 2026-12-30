# Jak pracujemy

Tak działa dziś strona główna. Inne repozytoria mogą się różnić; rozstrzyga ich
własny plik `AGENTS.md`.

## Droga zmiany

Porządek pochodzi z [Blacksmith Organization System](https://github.com/Sarverott/blacksmith-organization-system) (BOS):

```text
dev/<imię> → development → revision → testing → releasing → main
```

| Gałąź | Co się na niej dzieje |
| --- | --- |
| `dev/<imię>` | praca jednej osoby; każda funkcja ma własną gałąź i własny pull request |
| `development` | łączy pracę wszystkich |
| `revision` | przegląd |
| `testing` | wchodzi tu tylko to, co przeszło testy w prawdziwej przeglądarce |
| `releasing` | wersja dostaje tag i wydanie na GitHubie |
| `main` | kanon; strona zostaje wdrożona |

## Zasady

- **Jedna zmiana to jeden commit, jedna funkcja to jeden pull request.**
- Commity są konwencjonalne: `typ(zakres): opis`.
- Funkcję najpierw opisuje się w OpenSpec: po co, co się zmienia i po czym poznać, że działa.
- Strona ma być kompletna bez JavaScriptu; skrypty tylko do niej dodają.
- Pytania, plany i decyzje trafiają do [dziennika](https://github.com/radiokociamuzyka/radiokociamuzyka.github.io/tree/main/docs/devlog),
  a słowa Setta są w nim zapisane dosłownie.

## Agenci AI

Przy kodzie pomagają agenci: **Cleo** (Claude Code), **Joker** (Codex) i **Jarvis**
(GitHub Copilot). Agent zatwierdza zmiany sam dopiero wtedy, gdy Sett wpisze go do
`.github/AUTHORS`. Wydań i wdrożeń agent nie robi bez polecenia.
