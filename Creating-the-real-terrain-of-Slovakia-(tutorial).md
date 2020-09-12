In this tutorial you can find out how to create the real terrain from data provided by Slovak Geoportal.
### Required software/tools:
* the demGenerator pack downloaded from this repo
* Python (3.6 or 3.7)
* Google Earth Pro
* QGIS
* AC3D or other program which can export objcts to KML format
* A web bowser

### Step 1: Install the Python environment and required modules
* Go to this site: [https://www.python.org/downloads/release/python-379/](https://www.python.org/downloads/release/python-379/) and download the executable installer (x86 (32-bit) or x86-64 (64-bit))
* Run the downloaded installer, check "Add Python ... to PATH" and choose "Customize installation" (see screenshot below)
![1.png](https://abload.de/img/1j7jy5.png)
* In the "Advanced options" screen check "Install for all users" and click "Install" (see screenshot below)
![2.png](https://abload.de/img/2mpkxa.png)
* After installation run the "requirementsVerifier" script from the demGenerator pack; it automatically installs the required modules.

### Step 2: Preparing the configuration file
* Make sure that the elevation data is available for area of interest for you – you can see an availability map below or [here](https://zbgis.skgeodesy.sk/mkzbgis/sk/teren)
![prehlad_lokalit_lls_njwjee.png](https://abload.de/img/prehlad_lokalit_lls_njwjee.png)
* Run the Google Earth Pro, then click "Tools" → "Options" and in the "Show Lat/Long" choose "Decimal Degrees". Apply the changes. (screen below)
![3.png](https://abload.de/img/3syjw9.png)
* Search for the interesting location and draw two lines of a certain length (e.g. ~2048 m for standard map, ~4096 m for 4x4 map, ~8192 m for 8x8 map) using ruler: west-east and north-south. They represents the map's extent.
![4.png](https://abload.de/img/449kf8.png)
* Create the placemark representating the center of your map.

(Page under construction)