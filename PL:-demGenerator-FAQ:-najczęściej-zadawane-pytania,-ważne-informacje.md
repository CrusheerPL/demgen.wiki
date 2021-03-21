**OSTRZEŻENIE: poradniki do narzędzia `demGenerator` są przeznaczone WYŁĄCZNIE dla osób posiadających umiejętność czytania/oglądania ze zrozumieniem oraz znających podstawy matematyki, informatyki i tworzenia map do gier z serii Farming Simulator. Osoby niedoświadczone i/lub mające niewystarczającą wiedzę na wspomniane tematy proszone są o zapoznanie się z odpowiednimi poradnikami i innymi materiałami instruktażowymi.**

**Autor ma prawo do ignorowania bądź usuwania:**
* **pytań bezsensownych,**
* **pytań pojawiających się w niniejszym FAQ,**
* **wpisów będących wynikiem niedbalstwa/nierozumienia treści poradnika**,
* **wpisów mających na celu poganiać, pospieszać i/lub obrażać,**
* **próśb o *****wykonanie terenu na zamówienie*****,**

**a także do blokowania ich autorów.**

**UWAGA: często używane przez niektórych użytkowników określenia typu `zdjęcia satelitarne`, `zdjęcia z google`, `mapa z google`, `przenoszenie terenu z google`, etc. są nieprawdziwe i wprowadzają w błąd. Google Earth jest używany tylko jako podgląd, wszelkie niezbędne dane (dane wysokościowe, ortofotomapy (przetworzone zdjęcia lotnicze, nie satelitarne)) są pobierane tylko z serwerów Geoportali poszczególnych krajów.**

**PAMIĘTAJ: nie czujesz się na siłach, żeby coś zrobić? Odpuść sobie, spróbuj później.**

**DISCLAIMER: z narzędzia demGenerator korzystasz wyłącznie na własną odpowiedzialność! Nie odpowiadam za ewentualne szkody powstałe podczas jego użytkowania.**
***
**PORADNIK cz. 1. (ukształtowanie terenu):** https://github.com/CrusheerPL/demGenerator/wiki/PL:-Tworzenie-terenu-do-mapy-(cz.-1.:-Ukszta%C5%82towanie-terenu)-%5BPolska%5D

**PORADNIK cz. 2. (tekstury terenu):** https://github.com/CrusheerPL/demGenerator/wiki/PL:-Tworzenie-terenu-do-mapy-(cz.-2.:-Tekstury-terenu)

***

**FAQ:**

1. *Czy tylko u mnie skrypt z demGenerator-a "mod2" się odpala ale po sekundzie się zamyka?*
    - Uruchom program `requirementsVerifier`. Gdyby się zapętlał, odinstaluj wymagane biblioteki poprzez wiersz poleceń **uruchomiony jako administrator** - komendy do wykonania: `python -m pip uninstall Pillow`, `python -m pip uninstall tqdm`; następnie ponownie uruchom wcześniej wspomniany program.
2. *Co zrobić gdy przy przenoszeniu z ac3d do google earth wywala mi to na innych koordynatach np : zamiast na 49 na 48?*
    - AC3D przyjmuje wartości dziesiętne wyłącznie z kropką jako separator dziesiętny (https://pl.wikipedia.org/wiki/Separator_dziesi%C4%99tny).
    - W Google Earth współrzędne powinny być pokazywane w stopniach dziesiętnych, jeśli nie, zmień to w opcjach programu.
3. *Chcę odpalić demGenerator_mod1 i ta konsola odpala się i po dosłownie pół sekundy się zamyka.*
    - Zalecane uruchomienie programu `confgen`, szczegóły w 1. części poradnika.
4. `Do you want to process all 'xy_*.txt' files from 'demGen_data' directory? (y/n)` *po odpaleniu dem generator mod 2 wyświetla mi się taki komunikat zamiast Tile number. jaka jest tego przyczyna?*
    - https://github.com/CrusheerPL/demGenerator/wiki/PL:-Tworzenie-terenu-do-mapy-(cz.-1.:-Ukszta%C5%82towanie-terenu)-%5BPolska%5D#krok-3-pobieranie-danych-wysoko%C5%9Bciowych-i-generowanie-dem
5. *Czy da się zrobić teren o większych wymiarach, np. 4x4 lub 8x8?*
    - W poradnikach wymiary żądanych terenów są podawane **wyłącznie jako przykłady** (bo bez przykładu nie można go (poradnik, nie teren) zrealizować (napisać/nagrać)). Więc **tak**, z tym że trzeba pamiętać o tym, że wymiary muszą być potęgą liczby 2, a rozdzielczość jest stała (2 m/px).
6. *[Czy ten poradnik] działa do [FS] 17?*
    - Działa dla FS 13 i nowszych.
7. *Czemu w GE ładuje mi się tektura podłoza a w grze już nie?*
    - Usuń z folderu, gdzie znajduje się i3d mapy, pliki z nazwami kończącymi się na .cache.
8. *Dlaczego w dem generatorze nie generuje mi się topo i shad?*
    - To nieistotne, jedno i drugie można usunąć, w niczym nie będzie to potrzebne.
9. *[...] gdy włączam mapę albo txt podloża udim albo czarne*
    - Sprawdź czy ścieżki do plików zadeklarowane w i3d mapy pokrywają się z ich rzeczywistą lokalizacją.
    - Sprawdź lokalizację i nazwy zapisanych przez siebie tekstur `ortho.._diffuse`, a także czy są one prawidłowo zapisane (kompresja DXT5 z mipmapami).
    - Sprawdź lokalizację pobranych tekstur terenu.
10. *Mam problem z DemGenerator_mod 3[/mapGen/weightMaps] po odpaleniu pojawia się konsola i znika*
    - https://github.com/OlafenwaMoses/ImageAI/issues/171
11. *W GE mam takie błędy: `Error: Failed to load terrain distance texture`*
    - W i3d mapy we wklejonych linijkach "layer" musisz zmienić w distanceMapId z "YY" na "4".
12. *[...] i3d edytowane, a przy wejściu w edytor mam biały ekran po czym program się wyłącza*
    - Zwróć uwagę na ścieżki z poniższego screena, ma być tak jak pokazano:

![34](https://abload.de/img/34p0ks2.png)

13. *Błąd wygląda tak, że po odpaleniu GE mapa jest płaska, [...] żadnych wzniesień*
    - Sprawdź, czy zastąpiłeś plik map_dem tym utworzonym poprzez demGenerator. Jeśli tak, a problem nie ustąpił:
    - Sprawdź plik konfiguracyjny `demGenerator_config` - wszystkie zapisane wartości współrzędnych muszą być różne.
    - Sprawdź wymiary płaszczyzny utworzonej w AC3D i zapisanej tam do pliku .kml.
***
Autor ma prawo do nanoszenia poprawek redakcyjnych i dodawania kolejnych punktów do sekcji FAQ.