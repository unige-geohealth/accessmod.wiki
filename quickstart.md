### Table of contents
* [Introduction](#introduction)
* [Installation](#installation)
* [First project](#create-your-first-project)
* [Uninstall](#uninstall)

# Introduction

_Accessmod 5_ uses a large range of open source libraries in background. This represents a complex environment that could be difficult to reproduce on a desktop computer. We choose to deliver this project in a virtual machine, so everyone can use it on a simple desktop computer without worrying about dependencies and configurations, licences, fees, expensive GIS software, etc.. The name of this virtual machine is [_accessmodServer_](https://github.com/fxi/accessmodServer). When installed, _accessmod 5_ is  available at this uri from a web browser : `http://localhost:8080`.

From a user point of view, [_accessmodServer_](https://github.com/fxi/accessmodServer) is a self-contained software. When switched on, it provides a single web application : [_accessmod 5_](https://github.com/fxi/accessModShiny).


To use _accessmodServer_ on a desktop computer, we need two others open-source software: 
- [Vagrant](https://www.vagrantup.com): a virtual environment management tool;
- [VirtualBox](https://www.virtualbox.org/):  a general-purpose virtualizer.

# Installation

## Hardware and software prerequisite
- Windows, Linux or Mac computer; 
- Administrator rights (depending on your os / configuration);
- A GIS software to prepare the data (spatial reference system, extent, resolution,etc..) and analyse the results. E.g. [Qgis](http://www.qgis.org/en/site/), [Grass](http://grass.osgeo.org/grass70), [Saga](http://www.saga-gis.org/), ArcGIS, etc.. Full list : [GIS software on wikipedia.org](http://en.wikipedia.org/wiki/List_of_geographic_information_systems_software#Desktop_GIS);
- Minimum 2GB of free RAM. Recommended: 3GB or more;
- Minimum 4GB of free disk space. Recommended: 20GB or more, depending on your dataset.

## First step
To use the virtual server on mac, linux or windows:
1. Clone or download [accessModServer](https://github.com/fxi/accessmodServer) to a folder on your computer. e.g: 
    - Linux or mac `$HOME/vm/accessModServer` ;  
    - Windows `c:\Users\<yourname>\vm\accessModServer`.
2. Download and install [VirtualBox](https://www.virtualbox.org/wiki/Downloads) ;
2. Download and install [Vagrant](https://www.vagrantup.com).

### Linux and Mac
1. Open a terminal and go to your accessmod folder. (e.g. cd `$HOME/vm/accessModServer`);
2. Enter this command : `vagrant up` (this could take a while to complete);
3. Open a web browser (preferably google chrome, firefox, opera or safari) and go to <http://localhost:8080/> or <http://192.168.38.38:3838/> .

### Windows
1. Navigate to the accessmod server folder (e.g. `c:\Users\<yourname>\vm\accessModServer`);
2. Holding the shift key, right click on the folder, then chose "open command window here"
3. type: `vagrant up` (this could take a while to complete);
4. open a browser (chrome, safari, firefox, opera) and go to <http://localhost:8080/> or <http://192.168.38.38:3838/>.


# Create your first project
## Prerequisite 
To create a new project, you will need at least a digital elevation model (DEM) projected in metric system, for the region to analyse. The map should be preferably projected with a coordinate reference system (CRS) of type "equal area". [More info on CRS](http://docs.qgis.org/2.0/en/docs/gentle_gis_introduction/coordinate_reference_systems.html).
You can download this kind of data from multiple sources, e.g.[csi.org](http://www.cgiar-csi.org/data/srtm-90m-digital-elevation-database-v4-1). In _accessmod 5_ every calculations will be based on the resolution and extent of this DEM map. 

Format supported (for now):
- [Geotiff](http://en.wikipedia.org/wiki/GeoTIFF) 
- [Esri grid](http://en.wikipedia.org/wiki/Esri_grid) (.adf files)

## Open the application
Launch a browser (Firefox, opera, safari, chrome or internet explorer 10+) and go to `http://localhost:8080`
[[img/project_001.png]]

* 1. click on "New location"
* 2. type a location name: e.g. "test_90_m"

[[img/project_002.png]]

* 3. choose a DEM dataset: here, a set of [ESRI Grid](http://en.wikipedia.org/wiki/Esri_grid) files (.adf)

[[img/project_003.png]]

* 4. After uploading process, you can see some information about the projection used and visualise the dataset extent on the right panel:

[[img/project_005.png]]

Done ! Your location is set and you can manage your maps!


## Manage maps




# Uninstall

To remove accessmod 5:

1. Delete the folder you've created in installation step
2. [Remove Vagrant](https://docs.vagrantup.com/v2/installation/uninstallation.html)
3. [Remove Virtual box](https://www.virtualbox.org/manual/ch02.html)
