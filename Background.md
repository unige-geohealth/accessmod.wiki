# Background

## Context
[World Health Organisation (WHO)](http://www.who.int/en/) has been working together with a team of experts in geographic mapping to conduct analysis on geographic access to health services. The results are used to inform policy discussions in low-and middle-income countries regarding inequities across regions and barriers that may hinder the population accessing quality health care. 

The analysis makes use of Accessmod, which is WHO Geographic Information System (GIS) software that works of the standard GIS ESRI ArcGIS platform but performs additional analytical functions, such as examining the capacity of each facility to deliver services, and to run scale up scenarios. These are important functions related to strategic planning and forecasting population health needs. 

AccessMod allows for taking into account conjointly the location and the maximum coverage capacity of each health care provider, the geographic distribution of the population, the environment that the patient will have to cross to reach the care provider, as well as the transportation mode s/he will be using, and the capacity of each facility to provide services (i.e., up to a threshold or saturation point).

## History of AccessMod 
Over the years, two versions of AccessMod have been freely shared with the public (Version 3.0, released in 2008, has been downloaded more than 1'000 times from ESRI’s ArcScript web site), and Version 4.0 for ArcGIS 9.3.1 has been downloaded 466 times since its release in June 2012, also accessible from ArcGIS online). AccessMod has been used to measure physical accessibility and geographic coverage in many low- and middle income countries including Rwanda, Namibia and Sao Tomé and Principe.

Lessons learnt from country application include challenges related to using GIS software that is tied to a specific system, namely ArcGIS which is the GIS package most commonly used around the world. Countries wanting to run Accessmod analysis are dependent on having the right version of ArcGIS available, meanwhile new versions are frequently released with cost implications for countries. 

## New version
There was a need for another strategy. We wanted to make AccessMod independent of ESRI products by using a suite of open-source products such that it can be run on any preferred GIS package (e.g., ArcGIS, QGIS, GRASS, etc.) thus benefitting the user community. Moreover this would facilitate development of future versions of AccessMod if additional functions were to be added. 

The new AccessMod5 is a standalone product in the form of a virtual machine with all libraries included (GRASS, R, Python). First, the GIS software extension will be open source and a public good to serve health planners and the GIS community. Secondly, functionalities will be improved in relation to the integration of a spatial optimization function when deciding on the location for potential new facilities when conducting a scaling up analysis. Such a function can be used to model scenarios for expanding population access to health services, but also have additional uses, such as modelling the supply chain in relation to transporting vaccines and medicines. In the latter case, the user would also enter coordinates for warehouses and run analysis on the travel time between facilities and warehouses. Third, the hierarchical mapping of facilities within the model will be facilitated, such that the user can run analysis of travel time between primary and secondary level facilities (i.e., in relation to the referral system).

Added value for low-and middle income countries will include easy and free access to a version of AccessMod that they can apply within a national context, without the need for external GIS software support and/or purchasing new GIS software. Given that use of GIS is expected to increase in the context of working towards UHC and attaining the sustainable development goals (SDGs) post 2015, making an independent version of AccessMod available will provide a foundation on which country GIS units can develop capacity and apply GIS to inform national policy discussions. 

Added value for WHO will include wider dissemination of a WHO-copyright GIS analytical tool that is already widely used in the scientific community, but for which the development will also mean increasing use in low and middle income countries. 
