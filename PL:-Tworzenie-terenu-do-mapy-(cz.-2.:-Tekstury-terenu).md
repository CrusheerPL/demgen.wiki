**UWAGA: PONIŻSZY PORADNIK NIE DOTYCZY FS 22! PO WERSJĘ DO TEJ GRY ZAPRASZAM TUTAJ: https://youtu.be/J8g9kKwJLQw**

***Wymagana umiejętność czytania ze zrozumieniem oraz znajomość podstaw matematyki, informatyki i tworzenia map do gier z serii Farming Simulator.***

Zanim zadasz pytanie, przeczytaj FAQ: https://github.com/CrusheerPL/demGenerator/wiki/PL:-demGenerator-FAQ:-najcz%C4%99%C5%9Bciej-zadawane-pytania,-wa%C5%BCne-informacje

W tym poradniku dowiesz się jak utworzyć tekstury terenu ze zdjęć pobranych poprzez narzędzie demGenerator.

**UWAGA:** często używane przez niektórych użytkowników określenia typu `zdjęcia satelitarne`, `zdjęcia z google`, `mapa z google`, etc. są nieprawdziwe i wprowadzają w błąd. Narzędzie `demGenerator` posiada funkcję **pobierania ortofotomap (przetworzonych zdjęć lotniczych) tylko z serwerów Geoportali poszczególnych krajów**, nie zdjęć satelitarnych.

Załóżmy, że mamy już gotowy plik z konfiguracją `demGenerator_config` - jak go przygotować, dowiesz się z [tego poradnika](https://github.com/CrusheerPL/demGenerator/wiki/PL:-Tworzenie-terenu-do-mapy-(cz.-1.:-Ukszta%C5%82towanie-terenu)-%5BPolska%5D). Tak samo jest z instalacją środowiska Python.

Potrzebna będzie oczywiście paczka `demGenerator`, najnowsza wersja pobrana z tego repozytorium, a także dość szybkie i stabilne połączenie internetowe. O czystej mapie, edytorze tekstu czy GIANTS Editorze nie trzeba wspominać.

### Krok 1.: Pobieranie i obróbka zdjęć lotniczych
* Uruchom `mapGen` i poczekaj, aż wyświetli się komunikat pozwalający na wyjście z programu klawiszem ENTER. Pamiętaj, że ilość pobranych zdjęć zależy wyłącznie od zadanych w konfiguracji wymiarów terenu - jedna tekstura ma pokryć obszar kwadratu o boku 1024 m, więc ich ilość jest równa `(l / 1024) ^ 2`, czyli `(wymiary terenu podzielone przez 1024) do kwadratu`. Pobrane zdjęcia będą się nazywały `orto_0`, `orto_1`, itd. Na przykład:

![tx1](https://abload.de/img/tx13njxy.png)
* Otwórz `orto_0` w programie paint.net. Kliknij `Warstwy` -> `Odbij pionowo`, a następnie `Plik` -> `Zapisz jako...`. W polu `Nazwa pliku` zmień `orto_0.png` na `ortho01_diffuse` i zmień typ na `Powierzchnia DirectDraw (DDS)`. Kliknij `Zapisz`.

**UWAGA:** Nie możesz nadać innej nazwy niż `orthoXX_diffuse` ze względu na to, że GE nie wczyta tekstury o nazwie innej niż ta zadeklarowana w pliku i3d mapy!

![tx2](https://abload.de/img/tx2kkjyy.png)
* Pojawi się nowe okienko. Ustaw parametry zapisu na takie jak na poniższym screenie - kompresja `BC3 (liniowy, DXT5)` + mipmapy. Kliknij OK:

![tx3](https://abload.de/img/tx37xjlj.png)
* Tak samo postępuj z kolejnymi pobranymi zdjęciami lotniczymi. Przykładowy rezultat:

![tx4](https://abload.de/img/tx4kwjos.png)

### Krok 2.: Składanie zdjęć lotniczych w jedną całość i tworzenie PDA (opcjonalnie)
* Otwórz `orto_0` w edytorze obrazów GIMP. Następnie zaznacz pozostałe zdjęcia i przeciągnij je do GIMPa, by je zaimportować:

![tx5](https://abload.de/img/tx5bgmjqs.png)
* Poszczególne obrazy składaj czwórkami przy użyciu narzędzia `Wyrównanie` (skrót: klawisz Q) według załączonego wzoru. Przykład jak to zrobić przedstawiono [w tym materiale video.](https://youtu.be/nCsjiH1cpAw)

![dg](https://abload.de/img/dg55kmu.png)
![tx6](https://abload.de/img/tx6rrk4s.png)

Przykładowy rezultat:

![tx7](https://abload.de/img/tx7w4jcr.png)
* Zapisz powstały obraz jako plik png - przyda się on przy szybkim tworzeniu pól: `Plik` -> `Wyeksportuj jako...` -> wpisz dowolną nazwę i na końcu `.png`.
* Przeskaluj obraz do wymiarów 2048x2048, klikając `Obraz` -> `Skaluj obraz`. Następnie go zaznacz i skopiuj (`Ctrl + A`, `Ctrl + C`), upewniając się wcześniej, że jest on zawarty w tylko jednej warstwie.
* Otwórz paint.net, wklej skopiowany obraz (`Ctrl + V`) i kliknij `Rozszerz obszar roboczy` (o ile się pojawi okienko z nim):

![tx8](https://abload.de/img/tx8n9jsb.png)
* Kliknij `Plik` -> `Zapisz jako`..., w nowym oknie przejdź do folderu, gdzie znajduje się PDA czystej mapy (zazwyczaj w `maps`, choć nie zawsze), następnie w polu `Nazwa pliku` wpisz `pda_map_H` i ustaw typ na `Powierzchnia DirectDraw (DDS)`. Kliknij `Zapisz` i potwierdź nadpisanie pliku, o ile pojawi się o tym stosowny komunikat.

![tx9](https://abload.de/img/tx90djak.png)
* Pojawi się nowe okienko. Ustaw parametry zapisu na takie jak na poniższym screenie - kompresja `BC1 (liniowy, DXT1)` **bez mipmap**. Kliknij OK:

![tx10](https://abload.de/img/tx10wwju9.png)

### Krok 3.: Przygotowanie czystej mapy
* Wejdź do folderu `maps` znajdującego się w czystej mapie. Utwórz w nim katalog `textures`, wejdź do niego i utwórz folder `terrain`.

***Kolejne 2 punkty dotyczą tylko FS19 i FS13.***
* Pobierz przeskalowane tekstury terenu [z tego linku](https://drive.google.com/drive/folders/1NKC8WcPvhpnJ9l2pQoeO3xgPuYJIWYvu?usp=sharing) (wybierz zipa odpowiadającego twojej czystej mapie).
* Wypakuj zawartość pobranego zipa do utworzonego wcześniej folderu `maps/textures/terrain`:

![tx11](https://abload.de/img/tx11yhjw9.png)

![tx12](https://abload.de/img/tx12xnke6.png)
* Przenieś utworzone w kroku 1. tekstury do wcześniej wspomnianego folderu `maps/textures/terrain`.
* Pobierz tzw. weightmapy [z tego linku](https://drive.google.com/drive/folders/1COyLoZuiRE7ImGm1E693eDdRzxrWcV5S?usp=sharing) (wybierz zipa odpowiadającego twojej czystej mapie i jej zakładanej wielkości).
* Wypakuj zawartość pobranego zipa do folderu, gdzie znajduje się DEM (`mapDE`, `map01`, `map` lub inny o podobnej nazwie, w zależności od wykorzystanej czystej mapy):

![tx13](https://abload.de/img/tx13mwkrk.png)
* Otwórz w przeglądarce plik XML z dodatkowymi linijkami do i3d mapy, odpowiedni do wersji FS i wielkości mapy - te wszystkie znajdują się [tutaj](https://drive.google.com/drive/folders/1UUsGsC9NHkGyQFB7gDF43-aNYnmoKgYe?usp=sharing).
* Otwórz w edytorze tekstu (np. Notepad++) i3d mapy. Wklej w odpowiednie miejsca linijki z otwartego pliku XML. Zapisz plik. **Nie zapomnij o dostosowaniu wklejonych ścieżek do plików weightmap (**`orthoXX_weight`**), by zgadzały się ze stanem faktycznym!**

***Kolejny punkt dotyczy wyłącznie FS 19.***
* W tym samym i3d mapy dalej otwartym w edytorze tekstu usuń `$data/maps/` ze ścieżek prowadzących do tekstur terenu (`$data/maps/textures/terrain/`, z wyjątkiem tych z dopisanym dalej `ground/`). Rezultat powinien być mniej więcej taki jak na poniższym screenie (ułożenie ścieżek może być różne). Oczywiście zapisz plik.

![tx14](https://abload.de/img/tx14tlj2i.png)
* Usuń pliki z nazwami kończącymi się na `.cache` (jeśli są) z folderu, gdzie znajduje się i3d mapy:

![96](https://abload.de/img/96yuj1z.png)

**I w tym momencie zdjęcia lotnicze powinny się pojawić na powierzchni terenu i w GE, i w grze.**

*Poradnik by Crusheer - ukończono 2021-02-13 00:22*

*Autor ma prawo do wprowadzania w przyszłości zmian redakcyjnych.*