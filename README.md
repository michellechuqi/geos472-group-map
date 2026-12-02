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

# Cartographic principles - Ira

# Map 1: Dissemination Areas in Metro Vancouver coloured by population density as reported in the 2021 Census

[Explore Map 1 here.](https://michellechuqi.github.io/geos472-group-map/maps/map1-code.html)

Map 1 seeks to look at how many people live in Metro Vancouver, and where they are located by dissemination areas within the Vancouver Census Metro Area (Vancouver CMACA).

Population data was taken from the 2021 Census and identified at the dissemination area level. Simply Analytics, a mapping and analytics platform accessible through UBC Library, provides both the shapefiles for the dissemination areas and the count population according to the 2021 Census. 

We normalised the population data by the area of the dissemination areas to make a field of data for population density. Exploratory data analysis through R Studio revealed how population density is distributed across Vancouver CMACA and provided the ranges for how population density should be classed using the natural breaks (Jenks) classification method. 

Now using JavaScript and MapLibre, we mapped the dissemination areas and coloured the choropleths according to the natural breaks ranges identified through R Studio. We consulted https://colorbrewer2.org/ for appropriate HEX codes for the choropleth colours. A map legend accompanies the map in a separate div container and CSS styling.

In addition to choropleth visualisation, hover and click popups further aid the user in exploring specific DAs, their population, and their population density.

# Map 2: Dissemination Areas in Metro Vancouver coloured by elevation as reported by GeoBC

[Explore Map 2 here.](https://michellechuqi.github.io/geos472-group-map/maps/map2-code.html)

Map 2 looks at the relationship between population, population density, and elevation in Vancouver CMACA. 

Elevation data was taken from GeoBC, who have made DEM tiles available for public use through the BC Open Data Portal. Using ArcGIS, the tiles covering Vancouver CMACA were mosaicked together. DEM values were aggregated by DA boundaries to get an average elevation value per DA, stored in a field per DA. We changed the mosaic to a colour map and exported it as a .tif to be used in the map. Users can toggle the DEM mosaic through clicking the Show/Hide DEM button.

Exploratory data analysis through R Studio revealed the natural breaks in elevation distribution. The number ranges were then used in the code.

The slider records a projected sea rise value that is then used to identify DAs with an aggregated elevation less than or equal to that value. The populations of those DAs are summed and reflected in the “___ people affected” text after clicking on the Highlight Affected DAs button.

# Limitations - Ira


## Data directory and sources

**DEM files**

Downloaded from (https://catalogue.data.gov.bc.ca/dataset/digital-elevation-model-for-british-columbia-cded-1-250-000).

The relevant tiles that cover all of Metro Vancouver are: 92g01w, 92g02e and w, 92g03e and w, 92g06e and w, 92g07e and w, 92g08w, 92g10e and w, 92g11e.

The mosaicked .tif output and .mbtiles and .pmtiles transformations are stored in the for-DEM directory.

**webMapData3.geojson**

From Simply Analytics, downloaded dissemination area boundaries at the Metro Vancouver CMACA extent and population as of 2021. Simply Analytics uses data from the 2021 Canada Census. Clipped to BC boundaries taken from the 2021 Census Boundary files to exclude most areas in water.

Then added elevation data from the DEMs to the shapefiles of DAs: one mean elevation value was calculated for each DA using the Zonal Statistics tool on ArcGIS Pro.

*Properties*:
* NAME: DAID and region
* population: # of residents in that DA
* elevation: majority of land in metres above mean sea level
* area_km2: area of that DA in sq km
* pop_density: # of residents per unit sq km
* pd_rounded: same as above but rounded to integer
* MEAN: mean elevation for that DA
* elev_rounded: same as above but rounded to integer

**maps/documentation.md**

The places in the maps' code files where AI was consulted. Other consultations are recorded as comments in the code files themselves.

The maps directory also contains the raw code for both interactive maps.
 
**Exploratory (aspatial) data analysis**

[https://michellechuqi.github.io/geos472-group-map/aspatial-eda/eda3.html](https://michellechuqi.github.io/geos472-group-map/aspatial-eda/eda3.html)


# Works cited

CMIP6 and Shared Socio-economic Pathways overview (n.d.). Government of Canada.
https://climate-scenarios.canada.ca/?page=cmip6-overview-notes.

College of Natural Resources & Science. (2025, April 29). Study Finds Flood Risk is Increasing in Pacific Northwest. Cal Poly Humboldt. 
https://now.humboldt.edu/news/study-finds-flood-risk-increasing-pacific-northwest

NASA & IPCC. (2025). Sea level rise projections in Vancouver, Canada in time frames from 2020 to 2150, by emission scenario (in meters) - Canada. [Data set]. Statista. https://www.statista.com/statistics/1472957/sea-level-rise-projections-in-vancouver-by-scenario/

DiPaola, F., Bhardwaj, A., & Sam, L. (2025). Generating an interactive online map of future sea level rise along the North Shore of Vancouver: methods and insights on enabling geovisualisation for coastal communities. https://arxiv.org/pdf/2304.07469. 

Lyle, T. S., & Mills, T. (2016). Assessing coastal flood risk in a changing climate for the City of Vancouver. Canadian Water Resources Journal, 41(1-2), 343–352. https://doi.org/10.1080/07011784.2015.1126695.

McClearn, M. (2018, May 14). For port of vancouver, underestimating pacific sea-level rises could come at a high price: B.C.'s lower mainland is a busy and constantly growing centre of pacific commerce, but as oceans rise, storm surges could leave many of the biggest facilities under water, Matthew McClearn reports. The Globe and Mail. https://www.proquest.com/newspapers/port-vancouver-underestimating-pacific-sea-level/docview/2038158703/se-2?accountid=14656.

City of Vancouver. (2015, December 15). City of Vancouver Coastal Flood Risk Assessment Phase II. https://vancouver.ca/files/cov/cfra-phase-2-final-report-oct-2016-revision.pdf.

Simonovic, S. P., & Peck, A. (2022). Resilience to climate change‐caused flooding-Metro vancouver case study. River, 1(1), 47-59. https://doi.org/10.1002/rvr2.6.

Drost, P. (2026, November 24). How king tides happen, and what that means amid flood warnings in B.C. CBC News. https://www.cbc.ca/news/science/king-tide-planetary-alignment-flooding-9.7434458.

Government of Canada. (2026). Vancouver (07735). [Data set]. https://www.tides.gc.ca/en/stations/07735.

Mulhern, O. (2020, August 10). Sea Level Rise Projection Map – Vancouver. Earth.Org. https://earth.org/data_visualization/sea-level-rise-by-2100-vancouver/.

Dura, T., Chilton, W., Small, D., Garner, A. J., Hawkes, A., Melgar, D., Engelhart, S. E., Staisch, L. M., Witter, R. C., Nelson, A. R., Kelsey, H. M., Allan, J. C., Bruce, D., DePaolis, J., Priddy, M., Briggs, R. W., Weiss, R., La Selle, S., Willis, M., & Horton, B. P. (2025). Increased flood exposure in the Pacific Northwest following earthquake-driven subsidence and sea-level rise, Earth, Atmospheric, and Planetary Sciences, 122(18). https://doi.org/10.1073/pnas.2424659122.

City of Vancouver. (2014, December). City of Vancouver Coastal Flood Risk Assessment Final Report. https://vancouver.ca/files/cov/cfra-phase-1-final_report.pdf.

Chan, K. (2016, November 3). $800-million storm surge barrier considered for False Creek. Daily Hive. https://dailyhive.com/vancouver/false-creek-storm-surge-barrier.
