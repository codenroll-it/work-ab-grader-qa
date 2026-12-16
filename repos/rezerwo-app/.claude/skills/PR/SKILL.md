---
name: PR
description: Publikuje na własnym forku i otwiera lub wskazuje jeden pull request do jploskonka/work-ab:main. Wywołaj tylko przez /PR.
disable-model-invocation: true
---

Wywołuj tylko przez `/PR`, z `repos/rezerwo-app`.

1. Sprawdź `git remote get-url --all origin` i `git remote get-url --push --all origin`. Wszystkie adresy muszą wskazywać na to samo repozytorium `OWNER/REPO` na GitHub.com. Zatrzymaj się przy rozbieżności lub braku adresu.
2. Odczytaj `$login` przez `gh api user --jq .login` i dane przez `gh api "repos/$repo"`, gdzie `$repo` to `OWNER/REPO` z kroku 1. Wymagaj zgodności `.full_name`, `.owner.login` równego `$login`, `.fork == true`, `.parent.full_name == "jploskonka/work-ab"` i `.permissions.push == true`. Zapisz `.default_branch` jako `$default`. Przy braku pola lub niespełnionym warunku zatrzymaj się.
3. Znajdź otwarty PR uczestnika do `jploskonka/work-ab:main`: `gh pr list --repo jploskonka/work-ab --base main --state open --author "$login" --json url,headRefName,headRepositoryOwner`. Uwzględnij tylko PR-y z jego forka. Jeśli istniejący PR używa innej gałęzi niż bieżąca, wskaż istniejący PR i zatrzymaj się; nie twórz drugiego i nie przełączaj gałęzi automatycznie. Odczytaj bazę przez `git fetch --no-tags --no-recurse-submodules https://github.com/jploskonka/work-ab.git refs/heads/main` i zapisz SHA `FETCH_HEAD` jako `$base`. Pokaż `git status --short`, `git log "$base..HEAD"` i `git diff "$base...HEAD"`. Jeśli nie ma pracy, zwróć URL istniejącego PR, jeśli jest, i zatrzymaj się.
4. Poproś o zgodę na publikację pokazanych commitów i o listę ścieżek do nowego commita, jeśli potrzeba. Wyklucz sekrety, `.env`, `.env.local`, `*.db` i dane produkcyjne również z commitów już zapisanych. Nie zmieniaj stage innych plików. Przy częściowo wystage’owanej wskazanej ścieżce zatrzymaj się.
5. Po zgodzie, jeśli jesteś na `$default` lub `main`, utwórz nową gałąź roboczą z bieżącego `HEAD`, również gdy cała praca jest już w commitach. Dodaj tylko zatwierdzone nowe pliki przez `git add --`, a nową pracę commituj przez `git commit --only --` ze wskazanymi ścieżkami. Nie commituj ponownie istniejącej pracy.
6. Ponownie porównaj z `$base`. Bez commitów do publikacji względem bazy, bez nazwy gałęzi albo na gałęzi `$default` lub `main` zatrzymaj się. Dla zatwierdzonej gałęzi `$branch` użyj `git push -u origin "HEAD:refs/heads/$branch"`. Bez force; nigdy nie wypychaj do upstream.
7. Sprawdź ponownie otwarte PR-y jak w kroku 3. Zwróć URL istniejącego PR dla tej gałęzi. Tylko jeśli uczestnik nie ma jeszcze PR, użyj `gh pr create --repo jploskonka/work-ab --base main --head "${login}:$branch"`. Jeśli istnieje PR z innej gałęzi, wskaż go i zatrzymaj się. Nie scalaj. Podaj także SHA wysłanego `HEAD` i wskaż kartę **Checks** PR-a w repozytorium warsztatu jako miejsce sprawdzenia Rooms CI.
