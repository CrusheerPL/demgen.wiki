W tym poradniku dowiesz się jak utworzyć ukształtowanie terenu do mapy na podstawie danych z [polskiego Geoportalu](https://geoprtal.gov.pl).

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

(under construction)