## Michelle H, Uku F, and Ira G's final project for GEOS 472 
Welcome :) Here you will find our narrative essay and where to do to retrieve what data or documentation.

# Introduction
Over the next 100 years sea levels around Vancouver are expected to rise approximately one meter (McClearn, 2018). This increase follows the most likely shared socioeconomic pathway (SSP) for the globe. SSP explains how population, economic growth, urbanization, and technology shape greenhouse gas emissions and by extension, the climate crisis and sea level rise (CMIP6 and Shared Socio-economic Pathways overview, n.d.) (Figure 1). Increases in sea level make catastrophic coastal flooding events more dangerous. For municipal and regional planners, the concern is not how to manage regular and predictable flooding events, but how to plan for irregular floods that typically bring catastrophic consequences. 

![Figure 1](visuals/fig1.png)
Figure 1: Sea level rise projections in Vancouver, Canada in time frames from 2020 to 2150, by emission scenario (in meters): (NASA & IPCC, 2025)

Planning for a strictly 1m increase misrepresents how coastal flooding events occur. Serious coastal flooding occurs when a combination of high tides and extreme weather push water significantly higher than the mean sea level (Drost, 2026). Over the last 19 years in Vancouver, the largest recorded difference between mean sea level and the high tide was 2.69m (Vancouver (07735), n.d.). Therefore, Vancouver can expect a future high tide plus the sea levels increase of one meter to be 3.69m higher than the current sea level. Additionally, Dura et al. (2025) found that an earthquake greater than magnitude in the Pacific Northwest could sink coastal land by up to two meters. Since Vancouver sits on an active fault line, this adds potential factors of coastal flooding for planners to consider. Excluding how a storm surge would raise sea levels in Vancouver, a combination of a major flood and an earthquake could flood land currently sitting over five meters above current sea level. Therefore, municipal and regional planners in the Metro Vancouver region need to understand where and how many people are at risk during natural disasters that temporarily pushes water levels up to five meters higher than current mean sea level. 

According to other research, our map underestimates sea level rise. Mulhern (2020) expects sea level rise in Vancouver to reach between three and five meters as a direct result of climate change, excluding any flooding event. He expects this to directly impact upwards of 350,000 people in Metro Vancouver (Figure 2). However, we consider this an overestimate since most research projects a one meter increase in sea levels. 

![Figure 2](visuals/fig2.png)
Figure 2: Sea level rise projections by 2100 for two scenarios with the amount of rise in meters indicated (mild = 3m; extreme = 5m). Population displacement indicated bottom right: (Mulhern, 2020)

A major flooding event would create costly outcomes. In 2014, the City of Vancouver investigated the effects of a one meter increase in sea levels. They found that a 500 year flood, a catastrophic flood, would displace 4000 households (City of Vancouver, 2014). The expanded floodplain from a 1m increase would include $7 billion worth of land and buildings (City of Vancouver, 2016). This figure does not include the damages of any potential flood. Proposed solutions to flooding risks in Vancouver are also expensive. Amongst many solutions, the City of Vancouver identified building sea barriers as a possible solution to sea level rise. However, a barrier at the entrance to False Creek would cost up to $800 million (Chan, 2016). This means planners must be certain of the necessity to build preventative and expensive infrastructure. Drawing from this report, Lyle and Mills (2016) identify improved mapping practices as an effective way to prepare for and mitigate the threat of coastal flooding events. Currently, their maps (Figure 3) include no analysis of the broader Metro Vancouver region and necessary interactivity to easily understand where and how many people are affected by a catastrophic flooding event. 

![Figure 3](visuals/fig3.png)
Figure 3: Coastal floodplain of City of Vancouver for the present and with sea level rise: (Lyle & Mills, 2016)

For this reason, we mapped the impacts of sea level rise on people across the metro Vancouver region. To simulate a catastrophic flood and the effect on people in the Metro Vancouver region, we examined which Dissemination Areas a sea level rise of up to five meters (a catastrophic flood) would affect. 

# Cartographic principles

# Map 1: Dissemination Areas in Metro Vancouver coloured by population density as reported in the 2021 Census
![Map 1](maps/map1-code.html)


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
