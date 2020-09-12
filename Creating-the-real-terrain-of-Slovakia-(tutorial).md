In this tutorial you can find out how to create the real terrain from data provided by Slovak Geoportal.
### Required software/tools:
* the demGenerator pack downloaded from this repo
* Python (3.6 or 3.7)
* Google Earth Pro
* QGIS
* AC3D or other program which can export objcts to KML format
* A web bowser

### Step 1: Install the Python environment and required modules
* Go to this site: https://www.python.org/downloads/release/python-379/ and download the executable installer (x86 (32-bit) or x86-64 (64-bit))
* Run the downloaded installer, check "Add Python ... to PATH" and choose "Customize installation" (see screenshot below)

![1.png](https://abload.de/img/1j7jy5.png)
* In the "Advanced options" screen check "Install for all users" and click "Install" (see screenshot below)

![2.png](https://abload.de/img/2mpkxa.png)
* After installation run the "requirementsVerifier" script from the demGenerator pack; it automatically installs the required modules.

### Step 2: Preparing the input data
* Make sure that the elevation data is available for area of interest for you – you can see an availability map below or [here](https://zbgis.skgeodesy.sk/mkzbgis/sk/teren)

![prehlad_lokalit_lls_njwjee.png](https://abload.de/img/prehlad_lokalit_lls_njwjee.png)
* Run the Google Earth Pro, then search for the interesting location and draw two lines of a certain length (e.g. ~2048 m for standard map, ~4096 m for 4x4 map, ~8192 m for 8x8 map) using ruler: west-east and north-south. They represent the map's extent. Of course, you can name these lines while saving them, for example "w-e" and "n-s".

![4.png](https://abload.de/img/449kf8.png)
* These lines will be in the "Temporary Places" group, save it **as KML file**:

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
### Step 3: Downloading the elevation data
* Go to the Geoportal: https://zbgis.skgeodesy.sk/mkzbgis/sk/teren and search for the interesting location, then go to the menu and choose `Export data` (`Export údajov`).

![11.png](https://abload.de/img/11b9qkos.png)
* Draw the shape which covers full area of your map, then select options like these from screen below, enter your e-mail and click `Export` (`Exportovať`). The link to download the package with DMR 5.0 data will be sent via e-mail.

![12.png](https://abload.de/img/1222kx5.png)
* Download the package from link sent via e-mail.

![13.png](https://abload.de/img/1364jas.png)

(Page under construction)