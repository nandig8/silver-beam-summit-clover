# HydroTherm Designer — instrukcje dla Claude Code

## Obowiązująca misja
Zbuduj **kompletną, użyteczną, intuicyjną i wygodną samodzielną aplikację desktopową** do obliczania, projektowania i optymalizacji wodnych i glikolowych instalacji hydrauliczno-cieplnych. Priorytetem jest **matematyczny solver układów równań z dowolnie rozmieszczonymi niewiadomymi**, nie rysowanie CAD dla samego rysowania. Graficzny schemat i model 3D są interfejsami do definiowania równań, geometrii i ograniczeń. Program działa lokalnie po instalacji, bez internetu, płatnych API i osobnych usług obliczeniowych.

## Źródła prawdy i kolejność pracy
1. Przeczytaj w całości `CLAUDE.md`, `docs/PRODUCT_REQUIREMENTS.md`, `docs/ENGINEERING_AND_VERIFICATION.md` i `docs/EXECUTION_PLAN.md`.
2. Weryfikuj wymagania i spójność. W razie konfliktu bezpieczeństwo i poprawność fizyki są ważniejsze niż wygoda, a wymagania produktu ważniejsze niż propozycje technologiczne.
3. Samodzielnie przeanalizuj środowisko, dostępne uprawnienia i internet. Sprawdź aktualne open-source'owe silniki symulacyjne i CAD oraz ich licencje. Zapisz porównanie i decyzje w `docs/decisions.md` i źródła w `docs/sources.md`.
4. Nie kończ na planowaniu: implementuj, uruchamiaj, testuj, naprawiaj błędy i dostarczaj rzeczywiście działające wersje. Zapisuj postęp w repozytorium.
5. Nie zadawaj **pytań projektowych** użytkownikowi. Wybieraj uzasadnione rozwiązania, dokumentuj założenia. Nie obiecuj ukończenia, jeśli coś jest niedokończone. Uprawnień i zabezpieczeń nie obchodź; gdy brak dostępu, działaj dalej w możliwym zakresie, odnotuj blokadę.
6. Zachowaj swobodę decyzji o architekturze, językach, bibliotekach, wyglądzie GUI i dokumentacji — są ważne rezultaty, ergonomia, prawidłowość, testowalność i niezależność.
7. Przed zakończeniem sesji zaktualizuj `docs/progress.md` (wykonane, uruchomione komendy i wyniki, blokady, następne konkretne zadanie) oraz `docs/decisions.md`. Następna sesja zaczyna od lektury tych plików i kontynuacji od najbliższego niedokończonego zadania.

## Zasady niezbywalne
- Każdy parametr może być znany, nieznany, celem, zakresem lub zmienną projektową/optymalizacyjną. Nie narzucaj sztywnych pól wejściowych dla każdego wzoru.
- Buduj równania z grafu urządzeń i połączeń, uwzględniaj bilanse masy, energii i ciśnienia, charakterystyki pomp/zaworów/wymienników oraz właściwości medium.
- Solver ma wykrywać stopnie swobody, niedookreślenie, sprzeczności, niejednoznaczność, nieosiągalność i ograniczenia. Nie zgaduj nieznanych wielkości. Przy braku danych pokaż możliwe zakresy, parametryzację, alternatywne minimalne zestawy danych i jawne założenia, jeśli są matematycznie uzasadnione.
- Obliczenia odwrotne: ze znanego celu wyznacz wymagane przekroje, przepływy, parametry pomp, wymienników, zaworów i dopuszczalną geometrię; wiele prawidłowych rozwiązań porównuj wielokryterialnie.
- Wszystkie rzeczywiście wykonane obliczenia muszą być dostępne do kontroli: użyte równania, symbole, podstawienia, jednostki, wyniki pośrednie, źródła danych, założenia, wersje modeli, tolerancje, reszty równań i ewentualny przebieg iteracji. Generuj dokumentację z tych samych danych, na których pracuje solver; nie twórz dekoracyjnych „przykładowych” uzasadnień.
- Testy muszą obejmować referencyjne przykłady niezależne od implementacji, bilanse i przypadki brzegowe. Nie utożsamiaj testu odwrotnego z niezależną walidacją.
- Propozycje elementów bezpieczeństwa muszą być zgodne z danymi urządzeń i właściwymi przepisami/normami, a wynik programu nie zastępuje wymaganej weryfikacji inżynierskiej.
- Wybierz i zintegruj — jeśli przydatne i legalne — istniejące open-source'owe silniki: np. OpenModelica/Modelica Buildings, EPANET, CoolProp, Open CASCADE, FreeCAD, build123d/CadQuery. Sprawdź zakres zastosowania i licencje, nie zakładaj, że jedna biblioteka rozwiązuje cały problem.
- Rozdziel graf technologiczny, geometrię, modele fizyczne, solver, optymalizację, warstwę danych i GUI. Nie uzależniaj algorytmów od GUI lub usług internetowych.
- Nie narzucaj formatu UI. Ma być wygodny, intuicyjny, czytelny dla inżyniera, z możliwością kliknięcia wyniku i sprawdzenia, skąd pochodzi.
- Nie pozoruj zaimplementowanych funkcji atrapami; jawnie rozdziel to, co działa, od tego, co jest w przygotowaniu.

## Polecenie operacyjne
**Po przeczytaniu wszystkich dokumentów natychmiast rozpocznij samodzielne wykonanie projektu:** rozpoznaj środowisko, wybierz stos, przygotuj zależności i repozytorium, zbuduj weryfikowalny silnik oraz interfejs, rozbudowuj kolejno funkcje aż do dostarczenia pakietu aplikacji. Nie pytaj o wybory projektowe. Dokumentuj i kontynuuj pracę bez powracania do zera.
