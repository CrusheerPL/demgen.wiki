**UWAGA: Wymagana umiejętność czytania ze zrozumieniem oraz znajomość podstaw matematyki, informatyki i tworzenia map do gier z serii Farming Simulator.**

Zanim zadasz pytanie, przeczytaj FAQ: https://github.com/CrusheerPL/demGenerator/wiki/PL:-demGenerator-FAQ:-najcz%C4%99%C5%9Bciej-zadawane-pytania,-wa%C5%BCne-informacje

W tym poradniku dowiesz się jak utworzyć ukształtowanie terenu do mapy na podstawie danych z [polskiego Geoportalu](https://geoportal.gov.pl).

Jako **przykład** posłuży mapa 4x4, tzn. o wymiarach (4096x4096) m. Równie mogą to być standardowe wymiary czy 8192x8192 lub jeszcze inne.

Uwaga: niektórzy mówią `przenoszenie terenu z google`, `mapa z google`, **ale to nieprawda** - Google Earth jest używany tylko jako podgląd, wszelkie dane niezbędne do utworzenia terenu są pobierane z Geoportalu.
### Potrzebne narzędzia/oprogramowanie:
* paczka `demGenerator` pobrana z tego repozytorium, wersja po aktualizacji z 12 września
* Python (3.6 lub 3.7, zalecana wersja: 3.7)
* Google Earth Pro
* AC3D lub inny program z możliwością zapisu modeli do formatu KML
### Krok 1.: Instalacja środowiska Pythona i wymaganych bibliotek
__(Ten krok można pominąć, jeśli Python i wymagane biblioteki są zainstalowane)__
* Przejdź do tej strony: https://www.python.org/downloads/release/python-379/ i pobierz instalator (`Windows x86-64 executable installer` dla systemu 64-bitowego lub `Windows x86 executable installer` dla systemu 32-bitowego)
* Uruchom pobrany instalator, zaznacz `Add Python ... to PATH` i wybierz `Customize Installation`:

![1.png](https://abload.de/img/1j7jy5.png)
* W ekranie `Advanced Options` zaznacz `Install for all users` i kliknij `Install`:

![2.png](https://abload.de/img/2mpkxa.png)
* Po zainstalowaniu uruchom skrypt `requirementsVerifier` z paczki `demGenerator` - on zainstaluje wymagane biblioteki, których brakuje.
### Krok 2.: Przygotowanie danych wejściowych
* Uruchom Google Earth Pro, znajdź interesującą Cię lokalizację, następnie za pomocą linijki narysuj i zapisz dwa przecinające się prostopadle odcinki **o długościach zbliżonych do docelowych wymiarów mapy** (w tym przykładzie: ~4096 m): **zachód-wschód** i **północ-południe**. One będą reprezentowały zasięg terenu. Ważne jest, by te linie były rysowane zgodnie z kierunkami geograficznymi. Przy zapisie te linie możemy nazwać np. odpowiednio `w-e` i `n-s`.

![3.png](https://abload.de/img/pl3j7jh4.png)
* Te odcinki znajdą się w grupie `Miejsca tymczasowe`, zapisz ją jako plik KML:

![4.png](https://abload.de/img/pl4nvk5t.png)
* Otwórz zapisany plik KML w edytorze tekstu i wylicz średnie wartości współrzędnych: szerokości i długości geograficznej:

![5.png](https://abload.de/img/pl5lakrz.png)
***
W tym przykładzie:
* n-s: `(50.49677748313952 + 50.45994824696512) / 2 = 50.47836286505232`
* w-e: `(20.96362876104947 + 21.02136498464185) / 2 = 20.99249687284566`
***
* Uruchom AC3D (lub inny program z możliwością zapisu modeli do formatu KML) i utwórz płaszczyznę (`plane` / `rect` / `rectangle`) [1, 2]. Umieść ją w pozycji `(0, 0, 0)` [3] i ustaw jej wymiary na te, jakie docelowo ma mieć mapa [4] (w tym przykładzie: 4096x4096 m). Następnie wyeksportuj ten obiekt do pliku KML [5]:

![6.png](https://abload.de/img/pl6o8kd5.png) ![7.png](https://abload.de/img/pl7vfk3i.png)
* W nowym okienku do pól `Latitude` i `Longitude` wklej wyliczone wartości współrzędnych **(Uwaga: zanim to zrobisz, zamień przecinki na kropki, jeśli są!)**:

![8.png](https://abload.de/img/pl86hkrl.png)
* Uruchom skrypt `confgen` z paczki `demGenerator`, wybierz zapisany plik KML, wprowadź kod kraju (`PL`), docelowe wymiary mapy (w tym przykładzie: `4096`), rozdzielczość terenu (`2`) i ilość kafelków (4^n, np. `1` czy `4`). Gdy skończysz, powinien się zapisać plik `demGenerator_config`.

![9.png](https://abload.de/img/pl9azkty.png)
* Uruchom skrypt `demGenerator_mod1` i poczekaj chwilę. Rezultat:

![10.png](https://abload.de/img/10gdj46.png)
### Krok 3.: Pobieranie danych wysokościowych i generowanie DEM
* Uruchom skrypt `demGenerator_mod2`. Wprowadź `y`, aby pobrać dane dla wszystkich kafelków. Poczekaj, aż pobieranie się skończy. Rezultat:

![19.png](https://abload.de/img/19v5j07.png)

**UWAGA:** czasami może być tak (zwłaszcza po godzinie 17:00), że pasek postępu nie porusza się - jeśli w tym samym czasie obserwujesz nagłe zwiększenie aktywności sieci (w zakresie odbierania), znaczy to, że zadziałało zabezpieczenie serwera. Gdy tak będzie, spróbuj następnego dnia, najlepiej w godzinach przed- i popołudniowych (ale przed godziną 17:00).
* Uruchom `demGenerator_mod3`, aby wygenerować DEM z pobranych danych. Zwróć uwagę na pojawiającą się w oknie konsoli wartość `height scale`:

![mod3](https://abload.de/img/21368jje.png)
* Jeśli wcześniej wspomniany parametr `height scale` będzie miał wartość inną niż 255:
  * otwórz plik i3d mapy w GE, zaznacz w oknie `Scenegraph` indeks `terrain`, a w oknie `Attributes` przejdź do zakładki `Terrain` i zmień wartość parametru `Height Scale` na tę, jaka się pojawiła podczas działania `_mod3`, następnie zapisz i zamknij GE:

  ![ge](https://abload.de/img/2149bjwr.png)
  * **lub** otwórz plik i3d mapy w edytorze tekstu, znajdź `<TerrainTransformGroup`, w tej linii odszukaj parametr `heightScale` i zmień jego wartość na tę, jaka się pojawiła podczas działania `_mod3`, następnie zapisz tak zedytowane i3d:

  ![np](https://abload.de/img/214e8kj9.png)
* Podmień `map_dem` z folderu `mapDE` (lub o podobnej nazwie) na to utworzone w tym poradniku (`map_dem_8`). Pamiętaj o dostosowaniu nazwy pliku.

Tworzenie i implementację tekstur terenu możesz zobaczyć w drugiej części poradnika (https://github.com/CrusheerPL/demGenerator/wiki/PL:-Tworzenie-terenu-do-mapy-(cz.-2.:-Tekstury-terenu))

**Tutorial by Crusheer – data ostatniej edycji: 2021-05-18**