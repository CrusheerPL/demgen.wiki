W tym poradniku dowiesz się jak utworzyć ukształtowanie terenu do mapy na podstawie danych z [polskiego Geoportalu](https://geoprtal.gov.pl).

Jako **przykład** posłuży nam mapa 4x4, tzn. o wymiarach (4096x4096) m. Równie mogą to być standardowe wymiary czy 8192x8192 lub jeszcze inne.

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