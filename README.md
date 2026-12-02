## Michelle H, Uku F, and Ira G's final project for GEOS 472 
Welcome :) Here you will find our narrative essay and where to do to retrieve what data or documentation.

# Introduction
Over the next 100 years sea levels around Vancouver are expected to rise approximately one meter (McClearn, 2018). This increase follows the most likely shared socioeconomic pathway (SSP) for the globe. SSP explains how population, economic growth, urbanization, and technology shape greenhouse gas emissions and by extension, the climate crisis and sea level rise (CMIP6 and Shared Socio-economic Pathways overview, n.d.) (Figure 1). Increases in sea level make catastrophic coastal flooding events more dangerous. For municipal and regional planners, the concern is not how to manage regular and predictable flooding events, but how to plan for irregular floods that typically bring catastrophic consequences. 

[!Figure 1.](https://github.com/michellechuqi/geos472-group-map/blob/narrative/visuals/fig1.png?raw=true)


## DEM files
Downloaded from https://catalogue.data.gov.bc.ca/dataset/digital-elevation-model-for-british-columbia-cded-1-250-000

The relevant tiles that cover all of Metro Vancouver: 92g01w, 02ew, 03ew, 06ew, 07ew, 08w, 10ew, 11e

## webMapData3.geojson
Metro Vancouver CMACA, dissemination areas, population as of 2021 downloaded from Simply Analytics. Simply Analytics uses data from the 2021 Canada Census. Clipped to BC boundaries taken from the 2021 Census Boundary files to exclude most areas in water.
I then added elevation data from the DEMs to the shapefiles of DAs: one mean elevation value was calculated for each DA.

**Properties**:
* NAME: DAID and region
* population: # of residents in that DA
* elevation: majority of land in metres above mean sea level
* area_km2: area of that DA in sq km
* pop_density: # of residents per unit sq km
* pd_rounded: above but rounded to integer
* MEAN: mean elevation for that DA
* elev_rounded: above but rounded to integer

## maps/map1-code.html
To view map: https://michellechuqi.github.io/geos472-group-map/maps/map1-code.html

It is a map of all dissemination areas in Metro Vancouver. User can zoom and pan around. They can hover over a DA and see its name and location, the population, and the # of people per 1 sq km. The choropleth values are by population density - user can refer to the legend for classification details.

## maps/map2-code.html
To view map: https://michellechuqi.github.io/geos472-group-map/maps/map2-code.html

It is a map of all dissemination areas in Metro Vancouver. User can zoom and pan around. They can hover over a DA and see its name and location, the elevation, and the population. The choropleth values are elevation values in metres above mean sea level - user can refer to the legend for further details.

## maps/documentation.md
The places in the maps' code files where AI was consulted. Other consultations are recorded as comments in the code files themselves.
 
## Exploratory (aspatial) data analysis:
https://michellechuqi.github.io/geos472-group-map/aspatial-eda/eda3.html
