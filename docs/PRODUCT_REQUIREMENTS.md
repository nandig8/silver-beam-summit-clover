# HydroTherm Designer — wymagania produktu

## Cel
Uniwersalna samodzielna aplikacja desktopowa do obliczeń, projektowania, automatycznego uzupełniania i optymalizacji wodnych oraz glikolowych instalacji hydrauliczno-cieplnych. Priorytet: matematyczny solver i dobór wymaganych parametrów. Interfejs ma być intuicyjny i wygodny; wybór UI pozostaw wykonawcy.

## Kluczowe scenariusze
1. **Analiza istniejącego układu:** użytkownik tworzy graf elementów i połączeń, podaje dowolny zestaw znanych parametrów, otrzymuje wszystkie jednoznacznie wyznaczalne przepływy, ciśnienia, temperatury, moce i opory.
2. **Uzupełnianie częściowego projektu:** użytkownik wstawia niektóre urządzenia i wymagane parametry w punktach, aplikacja identyfikuje brakujące elementy, parametry i połączenia i proponuje rozwiązania.
3. **Projektowanie od celu:** użytkownik definiuje źródła, odbiorniki, przyłącza, wymagania temperaturowe, przepływowe, ciśnieniowe, dostępną przestrzeń i ewentualne urządzenia obowiązkowe; aplikacja dobiera parametry, topologię i geometrię.
4. **Problem odwrotny:** dowolny poprawny podzbiór zmiennych (np. moc, temperatury, przepływ, charakterystyka urządzenia, ograniczenia) może być danymi lub niewiadomymi. Nie wymagaj sztywnego kierunku obliczeń.
5. **Audyt:** po wybraniu wyniku lub elementu użytkownik śledzi faktyczne równania, dane, podstawienia, kroki, źródła i odchyłki bilansów.

## Modele elementów
- Odcinki rur: średnice wewnętrzne, długości, osie 3D, rzędne, materiał, chropowatość, izolacja, warunki otoczenia.
- Kształtki i armatura: kolana, trójniki, redukcje, filtry, zawory odcinające, zwrotne, regulacyjne, mieszające i rozdzielające; porty, kierunki i charakterystyki Kv/Kvs/ζ, zależne od stanu i położenia.
- Pompy: krzywe Q–H, prędkość obrotowa, sprawność, ciśnienie, ograniczenia i punkt pracy.
- Wymienniki woda–woda, glikol–glikol i mieszane media: odrębne obie strony, przepływy, temperatury, opory, charakterystyki UA/NTU/LMTD w odpowiednich warunkach, dostępne dane katalogowe.
- Źródła i odbiorniki: silnik kogeneratora, wymiennik spalin, odbiornik klienta, chłodnica wentylatorowa; moc i charakterystyki pracy.
- Naczynia przeponowe, zawory bezpieczeństwa, odpowietrzniki, spusty, przyrządy pomiarowe i czujniki oraz wymagane punkty montażowe.
- Media: woda, glikol etylenowy i propylenowy w zadanym stężeniu, zależności właściwości od temperatury.

## Zmienna i cel
Każda zmienna może być KNOWN, UNKNOWN, RANGE, TARGET, DESIGN lub OPTIMIZE; dopuszczalne: jednostka, zakres, precyzja, źródło, priorytet, powiązania. Sprzeczne dane nie mogą być maskowane domyślnymi wartościami. Przy niedookreśleniu aplikacja ma wykazać możliwe wyniki, ograniczenia lub najmniejsze zestawy dodatkowych danych. Przykłady podpowiedzi: krzywa pompy zamiast zadanej wartości przepływu; parametr UA zamiast szczegółowej geometrii wymiennika.

## Edytor
- Ręczny: rysowanie osi rur jako odcinków i łamanych w 3D, wstawianie oraz łączenie urządzeń.
- Półautomatyczny: umieszczanie niektórych elementów i przyłączy, automatyczne propozycje tras.
- Automatyczny: wyznaczanie wariantów sieci i geometrii na podstawie bryły przestrzeni, przeszkód, przyłączy, wymaganych parametrów i technologii.
- Trasy muszą respektować kolizje, dostęp serwisowy, minimalne odległości i promienie gięcia tam, gdzie dotyczą danego medium i technologii.
- Rozdziel schemat technologiczny (graf) i geometrię 3D; zadane współrzędne wpływają na hydraulikę i rozmieszczenie, lecz nie wymuszają błędnej topologii.
- Użytkownik może odczytać wyniki bezpośrednio na schemacie, z przejściem do śladu obliczeń.

## Wyniki i optymalizacja
Przepływy masowe/objętościowe, prędkości, ciśnienia, straty, moce, temperatury w każdym węźle i po obu stronach wymiennika, objętości, zapasy względem ograniczeń oraz dobór średnic, pomp, wymienników i armatury. Warianty oceniaj według bezpieczeństwa i zgodności (ograniczenia twarde), wykonalności oraz kosztu, energii, gabarytów i niezawodności (wagi użytkownika). Oddziel wyniki obliczeń od ofert katalogowych i wartości przykładowych.

## Przypadek referencyjny
Kogenerator: silnik podgrzewa medium, odzysk dodatkowego ciepła ze spalin, wymiennik klienta, regulacja zbyt zimnego powrotu domieszką gorącego medium, regulacja zbyt ciepłego powrotu poprzez chłodnicę wentylatorową i zawory trójdrogowe; pompa, czujniki, ograniczenia minimalnego przepływu i maksymalnego ciśnienia, obiegi oraz stany awaryjne. **Opis funkcjonalny nie jest gotowym P&ID**: algorytm ma znaleźć i zweryfikować poprawną topologię, a nie domyślnie uznać opis za hydraulicznie poprawny.

## Działanie bez sieci
Aplikacja wykonywalna na komputerze użytkownika, obliczenia lokalne, brak obowiązkowego logowania, abonamentu, API, serwerów i modeli AI. Dane katalogowe można aktualizować opcjonalnie online, ale podstawowa funkcjonalność musi działać offline.

## Doświadczenie użytkownika
Oceń użyteczność na realizowanych zadaniach: czas konfiguracji obiegu, łatwość odnalezienia niewiadomych i ograniczeń, czytelność alarmów, możliwość prześledzenia wyniku, porównanie wariantów. Nie narzucamy układu okien ani stylu graficznego.

## Definicja ukończenia
Nie myl makiety, prototypu obliczeniowego i kompletnej aplikacji. Każda funkcja ma status: wykonana i zweryfikowana / wykonana bez walidacji / częściowa / niewykonana. Nie przedstawiaj produktu jako kompletnego, jeżeli brakuje istotnych wymagań.
