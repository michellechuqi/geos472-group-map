## Michelle H, Uku F, and Ira G's final project for GEOS 472 
Welcome :) Here you will find our narrative essay and where to retrieve what data or documentation.

[To view everything on GitHub Pages, click here](https://michellechuqi.github.io/geos472-group-map/)

# A Cartographic Analysis of Sea Level Rise and Coastal Flooding in Metro Vancouver
How many people are affected by different sea level rises in Metro Vancouver, and where do they live?

# Introduction
Over the next 100 years sea levels around Vancouver are expected to rise approximately one meter (McClearn, 2018). This increase follows the most likely shared socioeconomic pathway (SSP) for the globe. SSP explains how population, economic growth, urbanization, and technology shape greenhouse gas emissions and by extension, the climate crisis and sea level rise (CMIP6 and Shared Socio-economic Pathways overview, n.d.) (Figure 1). Increases in sea level make catastrophic coastal flooding events more dangerous. For municipal and regional planners, the concern is not how to manage regular and predictable flooding events, but how to plan for irregular floods that typically bring catastrophic consequences. 

![Figure 1](visuals/fig1.png)
Figure 1: Sea level rise projections in Vancouver, Canada in time frames from 2020 to 2150, by emission scenario (in meters): (NASA & IPCC, 2025)

Planning for a strictly 1m increase misrepresents how coastal flooding events occur. Serious coastal flooding occurs when a combination of high tides and extreme weather push water significantly higher than the mean sea level (Drost, 2026). Over the last 19 years in Vancouver, the largest recorded difference between mean sea level and the highest water level was 2.69m (Figure 2). Therefore, Vancouver can expect a future high tide plus the sea levels increase of one meter to be 3.69m higher than the current sea level. Additionally, Dura et al. (2025) found that an earthquake greater than magnitude in the Pacific Northwest could sink coastal land by up to two meters. Since Vancouver sits on an active fault line, this adds potential factors of coastal flooding for planners to consider. Excluding how a storm surge would raise sea levels in Vancouver, a combination of a major flood and an earthquake could flood land currently sitting over five meters above current sea level. Therefore, municipal and regional planners in the Metro Vancouver region need to understand where and how many people are at risk during natural disasters that temporarily pushes water levels up to five meters higher than current mean sea level.

![Figure 2](visuals/fig2.png)
Figure 2: Water heights in Vancouver: (Vancouver (07735), n.d.)

According to other research, our map underestimates sea level rise. Mulhern (2020) expects sea level rise in Vancouver to reach between three and five meters as a direct result of climate change, excluding any flooding event. He expects this to directly impact upwards of 350,000 people in Metro Vancouver (Figure 3). However, we consider this an overestimate since most research projects a one meter increase in sea levels. 

![Figure 3](visuals/fig3.png)
Figure 3: Sea level rise projections by 2100 for two scenarios with the amount of rise in meters indicated (mild = 3m; extreme = 5m). Population displacement indicated bottom right: (Mulhern, 2020)

A major flooding event would create costly outcomes. In 2014, the City of Vancouver investigated the effects of a one meter increase in sea levels. They found that a 500 year flood, a catastrophic flood, would displace 4000 households (City of Vancouver, 2014). The expanded floodplain from a 1m increase would include $7 billion worth of land and buildings (City of Vancouver, 2016). This figure does not include the damages of any potential flood. Proposed solutions to flooding risks in Vancouver are also expensive. Amongst many solutions, the City of Vancouver identified building sea barriers as a possible solution to sea level rise. However, a barrier at the entrance to False Creek would cost up to $800 million (Chan, 2016). This means planners must be certain of the necessity to build preventative and expensive infrastructure. Drawing from this report, Lyle and Mills (2016) identify improved mapping practices as an effective way to prepare for and mitigate the threat of coastal flooding events. Currently, their maps (Figure 4) include no analysis of the broader Metro Vancouver region and necessary interactivity to easily understand where and how many people are affected by a catastrophic flooding event. 

![Figure 4](visuals/fig4.png)
Figure 4: Coastal floodplain of City of Vancouver for the present and with sea level rise: (Lyle & Mills, 2016)

For this reason, we mapped the impacts of sea level rise on people across the metro Vancouver region. To simulate a catastrophic flood and the effect on people in the Metro Vancouver region, we examined which Dissemination Areas a sea level rise of up to five meters (a catastrophic flood) would affect. 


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

Elevation data was taken from GeoBC, who have made DEM tiles available for public use through the BC Open Data Portal. Using ArcGIS, the tiles covering Vancouver CMACA were mosaicked together. DEM values were aggregated by DA boundaries to get an average elevation value per DA, stored in a field per DA. We changed the mosaic to a colour map and exported it as a .tif. We used QGIS to transform the TIFF into an .mbtiles file and then into a .pmtiles file to be displayed as a zoomable layer in the MapLibre code. and then Users toggle the DEM mosaic through clicking the Show/Hide DEM button.

Exploratory data analysis through R Studio revealed the natural breaks in elevation distribution. The number ranges were then used in the code.

The slider records a projected sea rise value that is then used to identify DAs with an aggregated elevation less than or equal to that value. The populations of those DAs are summed and reflected in the “___ people affected” text after clicking on the Highlight Affected DAs button.

# Cartographic principles

Our first map is a choropleth population density map, and because it represents multiple features of the same kind, it is most helpful to feature a single hue ot two adjacent hues (Bartels & van Beurden, 1998; Ingram, n.d.; United Nations, 2009). The hue chosen to symbolize density is less relevant to the interpretation of the data than is the value (or lightness) given to that hue: as population density does not have a widespread, conventionally established hue, the darker areas symbolize greater magnitudes of data, in this case a higher population density. It is, however, also conventionally acceptable to combine adjacent hues for population density, so long as there is a clear progression from less dominant to more dominant colours. (United Nations, 2009)

Similar to our first map, map 2 is a choropleth map which uses value contrast to differentiate between, and bring attention to, certain features using adjacent hues of increasing intensity (United Nations, 2009). For this map, we chose to use a warmer colour scheme going from light yellow to an orange so that higher elevation areas, where one is safest from flooding, will be the easiest areas to spot and differentiate from the base map’s green and blue colour scheme. The slider and buttons increase interactivity and allow you to highlight DAs affected by sea level rises. Affected DAs are highlighted in red as a conventional sign of danger (Bartels & van Beurden, 1998).

*On classification*

Because population density varies so much across space, and high-magnitude areas are often close in proximity and quite small, colours can not be chosen in direct proportion to the values of the data (United Nations, 2009). Similarly, there are areas that have wide elevation ranges and we do not want to dramatically skew the choropleth by relegating most areas to one class and having select areas dominate most of the remaining classes (Bartels & van Beurden, 1998). Because of this, we chose to use natural breaks for both maps, as they group observations with similar elevation values into classes, rather than defining each class with equal intervals and letting the data points fall into the classes on their own. It should be mentioned that natural breaks, in grouping areas with such similarity, risk exaggerating the differences between classes, especially for those who are unfamiliar with data ranging methods. However, given the dramatic range of data values in both population density and elevation (especially in the northern parts of Vancouver CMACA), natural breaks were chosen to ensure that classes are distinguishable from one another and convey meaningful observations.

# Limitations

Both of our maps' utility is constrained by the modifiable areal unit problem (MAUP), which occurs when visually represented data produce varying results based on the spatial units used, which in this case are dissemination areas (Fotheringham & Wong, 1991), as illustrated in Figure 5. The primary issue arising from the MAUP is that variation between areas sharply decreases as spatial units become larger: data is aggregated throughout the area and presented as one value, giving the illusion that features are not as variable as they are in reality, and hiding small concentrated extremes that would otherwise be represented better with a smaller spatial unit (Fotheringham & Wong, 1991; Openshaw & Taylor, 1979, as cited in Chu et al., 2021). The ways this shows up on our maps are in smoothing out population density and elevation, with elevation in particular having its topographic extremes hidden, making analysis focused on elevation far less accurate.

![Figure 5](visuals/fig5.png)

Figure 5: Example of the effect of the Modifiable Areal Unit Problem on different spatial units (Bartels & Beurden, 1998).

Both maps make use of pop-ups to display information about DAs, and in line with the lack of visual clarity between smaller potential areas within large DAs, pop-ups can present the illusion of spatial precision when displaying exact values (such as elevation or density) over a specific point clicked by a map user. 

On the side of real-world effectiveness, we took a ‘bathtub model’ approach to marking DAs as in danger, which is critiqued by Sanders in the article “Flooding is Not Like Filling a Bath” (2024). The primary issue with this model is that in real life, water does not function as a flat, horizontal surface that extends over land (Sanders et al., 2024). Instead, for accurate analysis, one must take account of peak times, water drainage, and the physics of fluid motion. Using the bathtub model tends to mark low-lying areas with no hydraulic connection to rising water as in danger, fails to take into account urban and flood control infrastructure, and overall has been shown to potentially overestimate coastal flooding by more than 200% (Vousdoukas et al., 2016, as cited in Sanders et al., 2024).


Despite the limitations, our maps provide a useful visualization of areas that are at risk of potential flooding, displaying spatial patterns of populations affected that can help inform further research and more detailed assessments of flood vulnerability in Metro Vancouver.


# Data directory and sources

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

Bartels, C. J., & van Beurden, A. U. C. J. (1998). Using geographic and cartographic principles for environmental assessment and risk mapping. Journal of Hazardous Materials, 61(1), 115–124. https://doi.org/10.1016/S0304-3894(98)00115-0.

City of Vancouver. (2015, December 15). City of Vancouver Coastal Flood Risk Assessment Phase II. https://vancouver.ca/files/cov/cfra-phase-2-final-report-oct-2016-revision.pdf.

City of Vancouver. (2014, December). City of Vancouver Coastal Flood Risk Assessment Final Report. https://vancouver.ca/files/cov/cfra-phase-1-final_report.pdf.

Chan, K. (2016, November 3). $800-million storm surge barrier considered for False Creek. Daily Hive. https://dailyhive.com/vancouver/false-creek-storm-surge-barrier.

Chu, S. H. Y., Tan, S.-Y., & Mortsch, L. (2021). Social Resilience to Flooding in Vancouver: The Issue of Scale. Environmental Hazards, 20(4), 400–415. https://doi.org/10.1080/17477891.2020.1834345.

CMIP6 and Shared Socio-economic Pathways overview (n.d.). Government of Canada.
https://climate-scenarios.canada.ca/?page=cmip6-overview-notes.

College of Natural Resources & Science. (2025, April 29). Study Finds Flood Risk is Increasing in Pacific Northwest. Cal Poly Humboldt. 
https://now.humboldt.edu/news/study-finds-flood-risk-increasing-pacific-northwest.

DiPaola, F., Bhardwaj, A., & Sam, L. (2025). Generating an interactive online map of future sea level rise along the North Shore of Vancouver: methods and insights on enabling geovisualisation for coastal communities. https://arxiv.org/pdf/2304.07469. 

Drost, P. (2026, November 24). How king tides happen, and what that means amid flood warnings in B.C. CBC News. https://www.cbc.ca/news/science/king-tide-planetary-alignment-flooding-9.7434458.

Dura, T., Chilton, W., Small, D., Garner, A. J., Hawkes, A., Melgar, D., Engelhart, S. E., Staisch, L. M., Witter, R. C., Nelson, A. R., Kelsey, H. M., Allan, J. C., Bruce, D., DePaolis, J., Priddy, M., Briggs, R. W., Weiss, R., La Selle, S., Willis, M., & Horton, B. P. (2025). Increased flood exposure in the Pacific Northwest following earthquake-driven subsidence and sea-level rise, Earth, Atmospheric, and Planetary Sciences, 122(18). https://doi.org/10.1073/pnas.2424659122.

Fotheringham, A. S., & Wong, D. W. S. (1991). The Modifiable Areal Unit Problem in Multivariate Statistical Analysis. Environment and Planning A: Economy and Space, 23(7), 1025–1044. https://doi.org/10.1068/a231025. 

Government of Canada. (2026). Vancouver (07735). [Data set]. https://www.tides.gc.ca/en/stations/07735.

Ingram, U. (n.d.). Chapter 2—Map Elements and Design Principles. Introduction to Cartography. OpenALG. Retrieved November 26, 2026, from https://alg.manifoldapp.org/read/introduction-to-cartography/section/b9662d0a-4926-4947-922d-a67a2cae0eec. 

Lyle, T. S., & Mills, T. (2016). Assessing coastal flood risk in a changing climate for the City of Vancouver. Canadian Water Resources Journal, 41(1-2), 343–352. https://doi.org/10.1080/07011784.2015.1126695.

McClearn, M. (2018, May 14). For port of vancouver, underestimating pacific sea-level rises could come at a high price: B.C.'s lower mainland is a busy and constantly growing centre of pacific commerce, but as oceans rise, storm surges could leave many of the biggest facilities under water, Matthew McClearn reports. The Globe and Mail. https://www.proquest.com/newspapers/port-vancouver-underestimating-pacific-sea-level/docview/2038158703/se-2?accountid=14656.

Mulhern, O. (2020, August 10). Sea Level Rise Projection Map – Vancouver. Earth.Org. https://earth.org/data_visualization/sea-level-rise-by-2100-vancouver/.

NASA & IPCC. (2025). Sea level rise projections in Vancouver, Canada in time frames from 2020 to 2150, by emission scenario (in meters) - Canada. [Data set]. Statista. https://www.statista.com/statistics/1472957/sea-level-rise-projections-in-vancouver-by-scenario/.

Sanders, B. F., Wing, O. E. J., & Bates, P. D. (2024). Flooding is Not Like Filling a Bath. Earth’s Future, 12(12), e2024EF005164. https://doi.org/10.1029/2024EF005164. 

Simonovic, S. P., & Peck, A. (2022). Resilience to climate change‐caused flooding-Metro vancouver case study. River, 1(1), 47-59. https://doi.org/10.1002/rvr2.6.

United Nations Department of Economic and Social Affairs. (2009). Handbook on Geospatial Infrastructure in Support of Census Activities. UN. https://doi.org/10.18356/30560942-en. 

Chan, K. (2016, November 3). $800-million storm surge barrier considered for False Creek. Daily Hive. https://dailyhive.com/vancouver/false-creek-storm-surge-barrier.
