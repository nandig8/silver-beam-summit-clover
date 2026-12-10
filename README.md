# HydroTherm Designer

Repozytorium startowe instrukcji dla Claude Code, dotyczących samodzielnej aplikacji desktopowej do obliczania i projektowania instalacji hydrauliczno-cieplnych.

**Stan:** specyfikacja i instrukcje. Nie ma jeszcze gotowego programu ani potwierdzonych obliczeń produkcyjnych.

## Gdzie zacząć
Claude Code powinien najpierw przeczytać:
1. [CLAUDE.md](CLAUDE.md)
2. [Wymagania produktu](docs/PRODUCT_REQUIREMENTS.md)
3. [Inżynieria i weryfikacja](docs/ENGINEERING_AND_VERIFICATION.md)
4. [Plan wykonania](docs/EXECUTION_PLAN.md)

Następnie ma samodzielnie realizować i testować aplikację, aktualizując postęp oraz dokumentując decyzje.

## Prompt startowy
> Pracuj w bieżącym repozytorium. Przeczytaj w całości CLAUDE.md i wszystkie wskazane w nim dokumenty. Traktuj je jako źródło wymagań i zasad projektu HydroTherm Designer. Samodzielnie sprawdź środowisko oraz aktualne biblioteki open source i ich licencje, wybierz technologie, przygotuj zależności, zaimplementuj, uruchom i testuj aplikację. Priorytetem jest matematyczny solver niewiadomych i problemów odwrotnych, fizyczna poprawność oraz pełny ślad rzeczywiście wykonanych obliczeń. Nie zadawaj pytań projektowych i nie zatrzymuj się na planowaniu. Dokumentuj postęp w repozytorium, kontynuuj kolejne zadania w granicach dostępnych uprawnień i możliwości sesji.

## Migracja
Dokumenty są zwykłymi plikami w repozytorium Git; można je przenieść do docelowego prywatnego repozytorium przez `git clone`, ustawienie nowego `remote` i `git push`, zgodnie z uprawnieniami i decyzją właściciela. Repozytorium tymczasowe jest publiczne — nie dodawaj haseł, tokenów ani poufnych danych klientów.
