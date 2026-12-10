# HydroTherm Designer — plan wykonania dla Claude Code

## Zasady realizacji
Pracuj autonomicznie, bez pytań projektowych, z dokumentacją i testami. Nie kończ sesji na opisie planu, jeśli możliwe jest wykonanie kolejnego konkretnego kroku. Zapisuj stan, aby następna sesja mogła rozpocząć dokładnie od bieżącego miejsca. Bez zgody nie obchodź blokad systemowych ani nie wykonuj destrukcyjnych działań. Utrzymuj projekt łatwy do przeniesienia do innego repozytorium.

## Etap 0 — rozpoznanie środowiska i zależności
Sprawdź system, zasoby, dostęp do internetu, kompilatory, wersje narzędzi i repozytorium. Przejrzyj biblioteki matematyczne, termofizyczne i CAD 3D, dopasuj licencje oraz wymagania offline. Uzasadnij stos; skonfiguruj środowisko odtwarzalne, automatyczne testy, budowanie i logi. Kryterium: nowy klon repozytorium daje się zbudować według README.

## Etap 1 — model matematyczny i obliczenia elementarne
Zbuduj graf portów, typowane zmienne i jednostki, statusy KNOW/UNKNOWN/RANGE/TARGET/DESIGN/OPTIMIZE, modele rur, armatury, pomp, źródeł, wymienników, mediów i bilanse. Zaimplementuj solver i analizę zależności, stopni swobody i ograniczeń. Kryterium: testy analityczne i numeryczne dla równań bezpośrednich i odwrotnych.

## Etap 2 — sieci i sprzężone rozwiązania
Rozwiązuj rzeczywiste sieci hydrauliczne i cieplne, charakterystyki urządzeń, gałęzie, pętle, punkty pracy, wymienniki dwustronne oraz niedookreślenie i sprzeczność. Kryterium: poprawne bilanse i zbieżność dla niezależnych przypadków testowych, jasny raport błędów.

## Etap 3 — problem odwrotny i dobór
Ustal parametry niezbędne do spełnienia zadanych temperatur, ciśnień i przepływów, wyznacz zakresy możliwych rozwiązań, ograniczenia długości i wysokości, dobieraj średnice, pompy, wymienniki i armaturę; optymalizacja wielokryterialna. Kryterium: cele technologiczne i granice rozwiązania obliczane bez ręcznego wymuszania wszystkich niewiadomych.

## Etap 4 — ergonomiczny interfejs
Zbuduj wygodny edytor schematów technologicznych, parametry przy elementach, statusy danych i niewiadomych, podgląd przepływów/temperatur/ciśnień, ślad obliczeń po kliknięciu, eksport i zapisywanie projektów. Technologię i wygląd GUI wybierz samodzielnie. Kryterium: inżynier tworzy i liczy projekt bez interakcji z kodem.

## Etap 5 — geometria i automatyczne projektowanie
Wykorzystaj odpowiedni istniejący silnik CAD, jeśli możliwy do integracji. Dodaj osie rur 3D, bryły ograniczeń, przeszkody, kontrolę kolizji, fizyczne długości i rzędne, ręczne i automatyczne trasowanie oraz warianty topologii. Kryterium: zaproponowane trasy są przestrzennie i hydraulicznie wykonalne.

## Etap 6 — pełny przykład kogeneratora
Silnik, odzysk ciepła ze spalin, wymiennik klienta, obejście do podgrzewania zimnego powrotu, chłodnica wentylatorowa do zbijania zbyt wysokiej temperatury, zawory trójdrogowe, pompa i czujniki. Zweryfikuj stan normalny, warianty obciążenia i awarie (brak odbioru ciepła, brak wentylacji, zatrzymana pompa). Dane syntetyczne tylko jawnie opisane; rzeczywiste parametry urządzeń wyłącznie ze sprawdzonych źródeł.

## Etap 7 — produkt gotowy do użycia
Instalator / pakiet desktopowy ze wszystkimi koniecznymi zależnościami działającymi lokalnie. Testy pełnego przepływu pracy, próbne projekty, eksport raportów, aktualny README, raport zgodności wymagań i znane ograniczenia.

## Rejestr przebiegu
Utrzymuj pliki `docs/progress.md`, `docs/decisions.md`, `docs/sources.md`, `docs/test-results.md`. Po każdym sensownym etapie zachowuj commit. Zawsze oznacz, co zostało naprawdę uruchomione i przetestowane, a co jest propozycją. Jeśli sesja się kończy, zapisz jednoznaczny punkt wznowienia; nie deklaruj pracy w tle bez uruchomionego mechanizmu.
