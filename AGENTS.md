# Projekty Rezerwo

Katalog `repos/` zawiera trzy projekty Rezerwo: `rezerwo-app`, `rezerwo-e2e` i `rezerwo-reports`.

Przed pracą przeczytaj [README warsztatu](README.md) i instrukcje w odpowiednim projekcie. Nie synchronizuj tych projektów z osobnymi repozytoriami upstream.

Bieżące zadanie: `repos/rezerwo-app/tickets/REZ-101.md`. Plany: `repos/rezerwo-app/.plans/REZ-101.md` i `repos/rezerwo-app/.plans/REZ-101-changes.md`. Nie przeglądaj `backup/`, chyba że uczestnik wyraźnie o to poprosi.

Uruchamiaj Claude Code lub GitHub Copilot CLI w katalogu głównym forka. Po ogłoszeniu publicznej aktywacji obsługuj `/start-task N` i `/submit-task N` wyłącznie po wpisaniu polecenia przez uczestnika. Samo polecenie nie daje zgody na zapis ani publikację. Nie konfiguruj oceniania ani testów Rooms na poszczególnych forkach.

Publikuj tylko na własny fork, po wyraźnej zgodzie uczestnika na pokazany zakres zmian i commitów. Używaj jednego PR-a do `jploskonka/work-ab:main`; nie scalaj go. Nie diagnozuj ani nie naprawiaj przygotowanych usterek frontendu przed zadaniem 5. W zadaniu 5 zmieniaj tylko kod aplikacji i dozwolone pliki agenta; zachowaj testy i konfigurację CI. Po każdej zmianie zakresu pokaż nowy podgląd i poczekaj na zgodę przed publikacją. Sprawdzaj Unit i E2E dla bieżącego SHA PR-a na karcie **Checks**. Pokaż końcowy diff i status CI do przeglądu.

Uruchom środowisko z katalogu głównego: `docker compose up -d --build --wait`. OpenWiki działa pod `http://127.0.0.1:8787/mcp`; nie rejestruj go w Claude Code automatycznie.

Aby znaleźć definicję C#, uruchom z `repos/rezerwo-app` polecenie `docker compose -f ../../compose.yml exec -T dotnet csharp-definition PLIK WIERSZ KOLUMNA`. Podaj ścieżkę względem `repos/rezerwo-app`; numeruj od 1. Dopisz `metody`, aby wypisać metody z dokumentu definicji. To polecenie powłoki, nie wbudowane narzędzie LSP Claude Code.
