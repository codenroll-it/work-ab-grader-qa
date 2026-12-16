# Warsztat Rezerwo

## Przygotowanie

Zainstaluj Docker Compose, GitHub CLI, Claude Code i .NET 10 SDK.

1. Utwórz fork [jploskonka/work-ab](https://github.com/jploskonka/work-ab/fork).
2. Sklonuj swój fork. W katalogu głównym klonu wykonaj:

   ```bash
   gh auth login
   docker compose up -d --build --wait
   cd repos/rezerwo-app
   claude
   ```

## Oddawanie zadań

Po pierwszym ćwiczeniu wpisz `/PR` w Claude Code. Sprawdź, czy PR prowadzi do `jploskonka/work-ab:main`. Wysyłaj kolejne zmiany na tę samą gałąź swojego forka.
Rooms CI działa w repozytorium warsztatu. Wyniki znajdziesz na karcie **Checks** swojego PR-a. Nie włączaj GitHub Actions na swoim forku. Jeśli PR czeka na zatwierdzenie uruchomienia, zgłoś to prowadzącemu.
