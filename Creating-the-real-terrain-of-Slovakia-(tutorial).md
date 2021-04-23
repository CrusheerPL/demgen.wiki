In this tutorial you can find out how to create the `map_dem` from data provided by Slovak Geoportal.
### Required software/tools:
* the `demGenerator` pack downloaded from this repo
* Python (3.6 or 3.7)
* Google Earth Pro
* QGIS (in this tutorial: 3.4 Madeira)
* AC3D or other program which can export objcts to KML format
* A web bowser

### Step 1: Install the Python environment and required modules
* Go to this site: https://www.python.org/downloads/release/python-379/ and download the executable installer (x86 (32-bit) or x86-64 (64-bit))
* Run the downloaded installer, check `Add Python ... to PATH` and choose `Customize installation` (see screenshot below)

![1.png](https://abload.de/img/1j7jy5.png)
* In the `Advanced options` screen check `Install for all users` and click `Install` (see screenshot below)

![2.png](https://abload.de/img/2mpkxa.png)
* After installation run the `requirementsVerifier` script from the `demGenerator` pack; it automatically installs the required modules.

### Step 2: Prepare the input data
* Make sure that the elevation data is available for area of interest for you – you can see an availability map below or [here](https://zbgis.skgeodesy.sk/mkzbgis/sk/teren)

![prehlad_lokalit_lls_njwjee.png](https://www.geoportal.sk/images/zbgis/lls/prehlad_lokalit_lls_na_poskytovanie.png)
* Run the Google Earth Pro, then search for the interesting location, draw and save two lines of a certain length (e.g. ~2048 m for standard map, ~4096 m for 4x4 map, ~8192 m for 8x8 map; in this example: ~4096 m) using ruler: west-east and north-south. They represent the map's extent. Of course, you can name these lines while saving them, for example `w-e` and `n-s`.

![4.png](https://abload.de/img/449kf8.png)
* These lines will be in the `Temporary Places` group, save it **as KML file**:

![5.png](https://abload.de/img/51xkmj.png)
* Open saved KML in the text editor (like Notepad++) and calculate the average values of longitude (w-e) and latitude (n-s) – screen below.

![6.png](https://abload.de/img/65rjtc.png)
***
In this case:
* w-e: `(17,99163603492564 + 18,04663155806484) / 2 = 18,01913379649524`
* n-s: `(48,11272020828166 + 48,14957578159566) / 2 = 48,13114799493866`
***
* Open AC3D (or other program which can export objects to KML file) and create the **plane (rectangle)** with the same dimensions as your map will have (in this example: 4096). Move the plane to "0, 0, 0" position. Click `File` → `Export` → `Google Earth KML`.

![7.png](https://abload.de/img/71ykwf.png)
* Paste the calculated coordinates into the `Latitude` and `Longitude` fields, then click `OK` and save.

![8.png](https://abload.de/img/8vajor.png)
* Run the `confgen` script from demGenerator pack, select saved KML, then enter the country code (`SK`), map's dimensions (in this example – `4096`), terrain's resolution (`2`) and tiles count (for example `1` or `4`). When you finish, the `demGenerator_config` file will be saved.

![9.png](https://abload.de/img/9gpjw2.png)
* Run the `demGenerator_mod1` script and wait a moment. Result:

![10.png](https://abload.de/img/10gdj46.png)
### Step 3: Download the elevation data
* Go to the Geoportal: https://zbgis.skgeodesy.sk/mkzbgis/sk/teren and search for the interesting location, then go to the menu and choose `Export data` (`Export údajov`).

![11.png](https://abload.de/img/11b9qkos.png)
* Select options like these from screen below, then draw the shape which covers full area of your map. Enter your e-mail and click `Export` (`Exportovať`). The link to download the package with DMR 5.0 data will be sent via e-mail.

![12.png](https://abload.de/img/1222kx5.png)
* Download the package from link sent via e-mail, then unzip it.

![13.png](https://abload.de/img/1364jas.png)
* Open QGIS. In the new project load the downloaded elevation data: `Layer` → `Add Layer` → `Add Raster Layer`; in the `Source` section click on the `...`, then go to the `ExportDMR/dmr` folder, choose the `w001001.adf` file and click `Add`. Close the `Data Source Manager`'s window.

![14.png](https://abload.de/img/148ejoy.png)
* Set the project's CRS to `EPSG:5514` (button is in the lower right corner):

![15.png](https://abload.de/img/15zwkko.png)
* Set the layer's CRS to `EPSG:5514`:

![16.png](https://abload.de/img/16l2jva.png)
* Open the Python console (1), then open the text editor (2), open the `demGenerator_mod2_qgis` script (3) and run it (4):

![17.png](https://abload.de/img/175ik01.png)
* Select the demGen_data directory and wait a moment:

![18.png](https://abload.de/img/1852k2d.png)

Result:

![19.png](https://abload.de/img/19v5j07.png)
### Step 4: Run the `demGenerator_mod3` script
Result:

`H(min): 110.64 m, H(max): 126.27 m, dH: 15.62 m, height scale: 255 m`

![20.png](https://abload.de/img/20w7kjc.png)

Creation and implementation of terrain textures you can see on the demGenerator tutorial on YouTube: https://youtu.be/4WGZ4wCk-Es?t=19m35s

**Tutorial by CrusheerPL – latest revision: 2021-04-23**