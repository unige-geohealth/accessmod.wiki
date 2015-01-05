* [Summary](#summary)
* [Instalation](#installation)
* [First project](#Create your first project)

# Summary

_Accessmod 5_ uses a large range of open source libraries in background. This represents a complex environment that could be difficult to reproduce on a desktop computer. We choose to deliver this project in a virtual machine, so everyone can use it on a simple desktop computer without worrying about dependencies and configurations, licences, fees, expensive GIS software, etc.. The name of this virtual machine is [_accessmodServer_](https://github.com/fxi/accessmodServer). When installed, _accessmod 5_ is  available at this uri from a web browser : `http://localhost:8080`.

From a user point of view, [_accessmodServer_](https://github.com/fxi/accessmodServer) is a self-contained software. When switched on, it provides a single web application : [_accessmod 5_](https://github.com/fxi/accessModShiny).

From an administrator, it's a few clicks to install. 

To use _accessmodServer_ on a desktop computer, we need two others open-source software: 
- [Vagrant](https://www.vagrantup.com): a virtual environment management tool. 
- [VirtualBox](https://www.virtualbox.org/)  a general-purpose virtualizer.

# Installation

## Hardware and software prerequisite
- Windows, Linux or Mac computer  
- Permission to install software on your computer. Or IT crew / administrator.
- A GIS software to prepare the data (spatial reference system, extent, resolution,etc..) and analyse the results. E.g. [Qgis](http://www.qgis.org/en/site/), [Grass](http://grass.osgeo.org/grass70), [Saga](http://www.saga-gis.org/), ArcGIS, etc.. Full list : [GIS software on wikipedia.org](http://en.wikipedia.org/wiki/List_of_geographic_information_systems_software#Desktop_GIS)
- Minimum 3GB of free RAM. (Recommended: 6GB or more)
- Minimum 4GB of free disk space. (Recommended: 20GB or more, depending on your dataset)


## First step
To use the virtual server on mac, linux or windows:
1. Clone or download [accessModServer](https://github.com/fxi/accessmodServer) to a folder on your computer. e.g: 
    - Linux or mac `$HOME/vm/accessModServer` ;  
    - Windows `c:\Users\<yourname>\vm\accessModServer` 
2. Download and install [VirtualBox](https://www.virtualbox.org/wiki/Downloads)
2. Download and install [Vagrant](https://www.vagrantup.com)

### Linux and Mac
1. Open a terminal and go to your accessmod folder. (e.g. cd `$HOME/vm/accessModServer`)
2. Enter this command : `vagrant up` (this could take a while to complete)
3. Open a web browser (preferably google chrome, firefox, opera or safari) and go to <http://localhost:8080/> or <http://192.168.38.38:3838/>

### Windows
1. Navigate to the accessmod server repository (e.g. `c:\Users\<yourname>\vm\accessModServer`)
2. Holding the shift key, right click on the folder, then chose "open command window here"
3. type: `vagrant up` (this could take a while to complete)
4. open a browser (chrome, safari, firefox, opera) and go to <http://localhost:8080/> or <http://192.168.38.38:3838/>


# Create your first project
## Prerequisite 
To create a new project, you will need at least a projected digital elevation model (DEM) of the region to analyse. You can download this kind of data from multiple projects, e.g.[csi.org](http://www.cgiar-csi.org/data/srtm-90m-digital-elevation-database-v4-1). In _accessmod 5_ every calculations will be based on the resolution and extent of this DEM map ! So you



## How to Manage maps ?