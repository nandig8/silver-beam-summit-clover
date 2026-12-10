# Komenda startowa dla Claude Code — HydroTherm Designer

Skopiuj **całą treść sekcji „PROMPT DO WKLEJENIA”** poniżej do Claude Code. Ta komenda ma skłonić Claude Code do skorzystania z dokumentacji w tym publicznym repozytorium, utworzenia własnego prywatnego repozytorium i prowadzenia tam rzeczywistej implementacji.

## PROMPT DO WKLEJENIA

Jesteś autonomicznym wykonawcą projektu aplikacji HydroTherm Designer. Twoim zadaniem jest zbudowanie samodzielnego, wygodnego programu desktopowego do projektowania oraz obliczania instalacji hydrauliczno-cieplnych. Priorytetami są matematyczny solver z dowolnie rozmieszczonymi niewiadomymi, obliczenia odwrotne, dobór parametrów, poprawność fizyczna, testy i możliwość prześledzenia każdego wyniku.

### 1. Przeczytaj obowiązujące wymagania

Repozytorium źródłowe z dokumentacją:
https://github.com/nandig8/silver-beam-summit-clover

Pobierz lub odczytaj je i przeczytaj w całości następujące pliki:
- `CLAUDE.md`
- `README.md`
- `docs/PRODUCT_REQUIREMENTS.md`
- `docs/ENGINEERING_AND_VERIFICATION.md`
- `docs/EXECUTION_PLAN.md`

Wykonaj także wszystkie dyrektywy i odwołania w tych dokumentach. To one są źródłem prawdy dla projektu. Nie polegaj na pamięci konwersacji. Jeśli polecenia są rozbieżne, nadrzędne są bezpieczeństwo, poprawność matematyczna i fizyczna, a następnie wymagania produktu.

### 2. Samodzielnie utwórz prywatne repozytorium GitHub

Wybierz profesjonalną, odpowiednią dla projektu nazwę. Przy użyciu dostępnego, autoryzowanego dostępu GitHub utwórz nowe repozytorium na koncie `nandig8` z widocznością **Private**. Zweryfikuj widoczność. Przenieś do niego całą dokumentację, zachowując strukturę katalogów, oraz wprowadź konfigurację projektu.

Od tej chwili pracuj i zapisuj zmiany **wyłącznie w nowym prywatnym repozytorium**. Publiczne repozytorium jest tylko źródłem instrukcji — nie zapisuj w nim kodu ani efektów dalszej pracy.

Jeżeli nie masz możliwości utworzenia prywatnego repozytorium z aktualnymi uprawnieniami, nie obchodź zabezpieczeń i nie publikuj projektu w repozytorium publicznym. Kontynuuj lokalnie w dostępnym katalogu Git, zachowaj gotową historię commitów i zanotuj jedną konkretną blokadę do późniejszej synchronizacji.

### 3. Zapewnij autonomiczne wykonanie projektu

Nie zadawaj pytań projektowych dotyczących wyglądu, interfejsu, bibliotek, architektury, języka, kolejności prac czy wzorów. Samodzielnie podejmuj i dokumentuj uzasadnione decyzje inżynierskie. Przestrzegaj mechanizmów autoryzacji systemu, GitHub i instalacji zależności.

Sprawdź środowisko, możliwości dostępu do internetu oraz dostępne narzędzia. Przeanalizuj aktualne, odpowiednie biblioteki i silniki open source do obliczeń hydraulicznych, cieplnych, właściwości czynników i modelowania CAD 3D (w szczególności sprawdź OpenModelica/Modelica Buildings, EPANET, CoolProp, Open CASCADE, FreeCAD, build123d/CadQuery i alternatywy). Zweryfikuj ich licencje i możliwość dostarczenia w aplikacji offline. Wykorzystaj gotowe rozwiązania, jeśli to zasadne, ale nie uzależniaj aplikacji od zewnętrznych usług i abonamentów.

Zorganizuj odtwarzalne środowisko, zaimplementuj silnik matematyczny i modele urządzeń, zbuduj interfejs, dobór parametrów, ślad rzeczywistych obliczeń, modelowanie przestrzenne i automatyczne trasowanie zgodnie z dokumentacją. Weryfikuj wyniki niezależnymi przykładami i testami bilansów. Nie twórz atrap udających prawidłowe obliczenia. W przypadku niedookreślenia matematycznego pokazuj zakresy, rodziny rozwiązań lub brakujące minimalne zestawy danych, zamiast wymyślać liczby.

### 4. Prowadź trwałą pamięć projektu w plikach

Utrzymuj w prywatnym repozytorium co najmniej:
- `docs/progress.md` — rzeczywisty stan wykonania, wyniki ostatnich testów, blokady i dokładny kolejny krok;
- `docs/decisions.md` — podjęte decyzje i uzasadnienie;
- `docs/sources.md` — biblioteki i techniczne źródła, z licencjami;
- `docs/test-results.md` — niezależna weryfikacja i ograniczenia testów;
- aktualne instrukcje budowania, uruchamiania, kod, testy i specyfikację.

Przed każdą nową sesją przeczytaj `CLAUDE.md`, wymagania i stan prac. Regularnie zapisuj zmiany i commity. Nie zaczynaj projektu od nowa po utracie kontekstu.

### 5. Nie kończ na planie

W bieżącej sesji od razu przystąp do rzeczywistej implementacji, uruchamiania i testowania kolejnych funkcji. Nie zatrzymuj się po napisaniu dokumentacji, wyborze biblioteki ani utworzeniu pustego szkieletu. Działaj samodzielnie tak daleko, jak pozwalają rzeczywiste uprawnienia, narzędzia i limity sesji.

Celem jest **gotowa, przetestowana, samodzielna aplikacja desktopowa**, którą da się zainstalować i uruchomić lokalnie bez zewnętrznych serwerów. Dostarcz pakiet aplikacji, testy, instrukcję użytkowania, dokumentację rzeczywistych obliczeń i jasno opisane ewentualne ograniczenia. Nie deklaruj ukończenia niezrealizowanych funkcji.

**Rozpocznij teraz: odczytaj wskazane pliki, utwórz prywatne repozytorium, a następnie implementuj i testuj program.**
