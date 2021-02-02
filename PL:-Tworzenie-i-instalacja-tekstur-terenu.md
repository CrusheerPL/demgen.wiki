*Under Construction*

W tym poradniku dowiesz się jak utworzyć tekstury terenu ze zdjęć pobranych poprzez narzędzie demGenerator.

Załóżmy, że mamy już gotowy plik z konfiguracją `demGenerator_config` - jak go przygotować, dowiesz się z [tego poradnika](https://github.com/CrusheerPL/demGenerator/wiki/PL:-Tworzenie-terenu-do-mapy-(cz.-1.:-Ukszta%C5%82towanie-terenu)-%5BPolska%5D). Tak samo jest z instalacją środowiska Python.

Potrzebna będzie oczywiście paczka `demGenerator`, najnowsza wersja pobrana z tego repozytorium, a także dość szybkie i stabilne połączenie internetowe. O edytorze tekstu czy GIANTS Editorze nie trzeba wspominać.

### Krok 1.: Pobieranie i obróbka zdjęć lotniczych
* Uruchom `mapGen` i poczekaj, aż wyświetli się komunikat pozwalający na wyjście z programu klawiszem ENTER. Pamiętaj, że ilość pobranych zdjęć zależy wyłącznie od zadanych w konfiguracji wymiarów terenu - jedna tekstura ma pokryć obszar kwadratu o boku 1024 m, więc ich ilość jest równa `(l / 1024) ^ 2`, czyli `(wymiary terenu podzielone przez 1024) do kwadratu`. Pobrane zdjęcia będą się nazywały `orto_0`, `orto_1`, itd. Na przykład:

![tx1](https://abload.de/img/tx13njxy.png)
* Otwórz `orto_0` w programie paint.net. Kliknij `Warstwy` -> `Odbij pionowo`, a następnie `Plik` -> `Zapisz jako...`. W polu `Nazwa pliku` zmień `orto_0.png` na `ortho01_diffuse` i zmień typ na `Powierzchnia DirectDraw (DDS)`. Kliknij `Zapisz`.

**UWAGA:** Nie możesz nadać innej nazwy niż `orthoXX_diffuse` ze względu na to, że GE nie wczyta tekstury o nazwie innej niż ta zadeklarowana w pliku i3d mapy!

![tx2](https://abload.de/img/tx2kkjyy.png)
* Pojawi się nowe okienko. Ustaw parametry zapisu na takie jak na poniższym screenie - kompresja `BC3 (liniowy, DXT5)` + mipmapy. Kliknij OK:

![tx3](https://abload.de/img/tx37xjlj.png)
* Tak samo postępuj z kolejnymi pobranymi zdjęciami lotniczymi.

### Krok 2.: Składanie zdjęć lotniczych w jedną całość i tworzenie PDA (opcjonalnie)
* Otwórz `orto_0` w edytorze obrazów GIMP. 