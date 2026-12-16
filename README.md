# Warsztat Rezerwo

## Przygotowanie

Zainstaluj Docker Compose, GitHub CLI, .NET 10 SDK oraz wybranego klienta: Claude Code lub GitHub Copilot CLI.

1. Utwórz fork [jploskonka/work-ab](https://github.com/jploskonka/work-ab/fork).
2. Sklonuj swój fork. W katalogu głównym klonu wykonaj:

   ```bash
   gh auth login
   docker compose up -d --build --wait
   ```

3. Zostań w katalogu głównym forka. Uruchom `claude` (Claude Code) albo `copilot` (GitHub Copilot CLI).

## Oddawanie zadań

Publiczna aktywacja oceniania i testów Rooms jeszcze czeka na uruchomienie przez prowadzącego dla całego warsztatu. Poczekaj na ogłoszenie aktywacji. Nie konfiguruj bota ani GitHub Actions na swoim forku.

Po aktywacji:

1. Przed rozpoczęciem ćwiczenia wpisz `/start-task N`, gdzie `N` to jeden dodatni numer zadania, np. `/start-task 1`. Sprawdź podgląd i osobno zatwierdź publikację. Używaj jednego PR-a do `jploskonka/work-ab:main` na wszystkie zadania. Nie scalaj go.
2. Przed oddaniem ćwiczenia wpisz `/submit-task N`. Sprawdź proponowane zmiany i commity przed wyrażeniem zgody na publikację. Kolejne zgłoszenia trafiają do tego samego PR-a.
3. Otwórz odnośnik do odpowiedzi bota zwrócony przez polecenie. Jeżeli odpowiedź jeszcze nie nadeszła, wróć do istniejącego zgłoszenia zamiast wysyłać nowe. W zadaniu 5 sprawdzaj wyniki Unit i E2E dla bieżącej wersji PR-a na karcie **Checks**.
