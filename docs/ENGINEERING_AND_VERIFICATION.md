# HydroTherm Designer — reguły fizyczne, solver i weryfikacja

## Architektura obliczeniowa
- Graf elementów z portami i orientacją; równania elementarne, równania węzłowe i sieciowe; strukturalna analiza zależności, stopni swobody i rzędu Jacobianu.
- Obsługa liniowych i nieliniowych układów, ograniczeń równościowych/nierównościowych, dyskretnych wyborów urządzeń i celów optymalizacji.
- Stabilne obliczenia sprzężonej hydrauliki i ciepła. Sprawdzaj istnienie, jednoznaczność, zbieżność i fizyczną poprawność rozwiązania; zwracaj diagnostykę.
- Używaj SI wewnętrznie, jawnego przeliczania jednostek na brzegu systemu, typowanych wielkości i kontroli wymiarowej.

## Hydraulika
- Ciągłość masy w węzłach i bilanse ciśnień/energii dla gałęzi; opory liniowe z Darcy–Weisbach, współczynniki tarcia zależne od przepływu i szorstkości, opory miejscowe, właściwe modele armatury.
- Krzywe pomp, sprawność i rzeczywisty punkt pracy wynikający z sieci, w tym regulacja obrotów.
- Ciśnienie hydrostatyczne i warunki brzegowe. W całkowicie wypełnionej zamkniętej pętli statyczne podnoszenie/opadanie zasadniczo się kompensuje, ale ciśnienie lokalne, minimalne ciśnienie i ryzyko kawitacji pozostają istotne.
- Rozróżniaj zawory trójdrogowe mieszające i rozdzielające, porty, kierunki, przecieki i charakterystyki rzeczywiste; nie zakładaj dowolnej zamienności.
- Stany zerowego przepływu, przepływu wstecznego, blokady, niepoprawnego podłączenia i przejściowe reżimy płynu wymagają diagnostyki.

## Ciepło
- Bilans energii każdej gałęzi, węzła i całego układu; uwzględniaj entalpię i zmienne właściwości czynnika tam, gdzie to potrzebne.
- Modele wymienników LMTD i epsilon-NTU zależnie od dostępnych danych i konfiguracji, ograniczenia temperatur, UA i opory hydrauliczne stron.
- Mieszanie strumieni, straty do otoczenia, silnik/CHP i wymiennik spalin z rzeczywistymi limitami producenta, chłodnica wentylatorowa z zależnością od temperatury otoczenia i przepływu powietrza.
- Ujęcie stacjonarne najpierw; model dynamiczny ma obejmować objętość i bezwładność cieplną, logikę regulacji oraz stany awaryjne w kolejnych etapach.

## Problem niedookreślenia
- Liczba równań nie wystarcza: badaj niezależność, rząd i zbiór dopuszczalnych rozwiązań.
- Parametr jednoznacznie rozwiązywalny: licz i pokaż ślad.
- Wiele rozwiązań: zakres/rodzina rozwiązań oraz alternatywy optymalizacyjne, bez fałszywej precyzji.
- Za mało danych: wskazuj **minimalne alternatywne zestawy informacji** pozwalające wyznaczyć cel, o ile można je obliczyć. Nie zastępuj niewiadomej zgadywaniem.
- Sprzeczność: wypisz niespełnione równania i ograniczenia, różnice i potencjalne przyczyny.

## Ślad obliczeń — konieczne
Generuj dokumentację z faktycznego grafu obliczeń, a nie niezależnie pisanych szablonów: identyfikator elementu/parametru, wersja modelu, równanie, znaczenie symboli, wartości i źródła, przeliczenie jednostek, konkretne podstawienia, kolejne kroki i wyniki, reszty równań, tolerancje, ostrzeżenia, kryteria i podsumowanie iteracji (pełne iteracje w trybie diagnostycznym). Zapewnij audyt całej sieci i eksport do czytelnego raportu oraz danych maszynowych. Zmiana danych unieważnia stare wyniki, a nie pokazuje ich jako aktualne.

## Dobór urządzeń a bezpieczeństwo
Nie dobieraj elementów bezpieczeństwa tylko według kosztu. Uwzględnij ograniczenia producentów, sposób pracy, rozszerzalność termiczną, lokalne ciśnienia, odpowiednie wymagania i potrzebę przeglądu inżynierskiego. Nie twórz fikcyjnych odniesień do punktów norm; źródła i zakres ich stosowania muszą być sprawdzalne.

## Walidacja
- Niezależne testy numeryczne z ręcznymi obliczeniami, literaturą lub wiarygodnymi danymi producenta.
- Odwracanie równania dla każdej poprawnie wyznaczalnej zmiennej.
- Bilanse masy i energii, reszty węzłowe, jednostki, zachowanie przy zerowych przepływach, wartościach granicznych, niemożliwych celach i danych sprzecznych.
- Testy regresyjne, właściwościowe, integracyjne, UI i obciążeniowe.
- Testy porównawcze niezależne od implementacji — sam test „wynik -> dane -> wynik” nie dowodzi poprawności fizycznej.
- Każda deklaracja „prawidłowe” odnosi się do konkretnego zakresu modeli, tolerancji i zestawu danych testowych.

## Przegląd bibliotek i źródeł
Przed implementacją sprawdź aktualne wersje, utrzymanie, limity i licencje: OpenModelica/Modelica Buildings, EPANET (z zastrzeżeniem: modelowanie sieci wodociągowych nie rozwiązuje całej termohydrauliki), CoolProp, Open CASCADE, build123d/CadQuery, FreeCAD oraz alternatywy. Użyj istniejących bibliotek, gdy odpowiednie, ale nie wymuszaj jednej na wszystkie podsystemy. Aplikacja ma działać offline z lokalnymi zależnościami; sprawdź legalność redystrybucji. Zapisz ustalenia wraz z linkami i datami w `docs/sources.md`.
