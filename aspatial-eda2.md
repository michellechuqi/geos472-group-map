Examining population and elevation distribution of Metro Vancouver
Dissemination Areas
================
Michelle Huang
2026-12-01

Packages used: sf, ggplot2, classInt, dplyr.

``` r
library(sf)
library(ggplot2)
library(classInt)
library(dplyr)
```

Reading GeoJSON:

``` r
mapData <- st_read('https://raw.githubusercontent.com/michellechuqi/geos472-group-map/main/webMapData2.geojson')
```

    ## Reading layer `webMapData2' from data source 
    ##   `https://raw.githubusercontent.com/michellechuqi/geos472-group-map/main/webMapData2.geojson' 
    ##   using driver `GeoJSON'
    ## Simple feature collection with 3590 features and 7 fields
    ## Geometry type: MULTIPOLYGON
    ## Dimension:     XY
    ## Bounding box:  xmin: -123.4319 ymin: 49.00192 xmax: -122.4087 ymax: 49.57428
    ## Geodetic CRS:  WGS 84

## For population

Distribution of population via histogram:

``` r
ggplot(mapData, aes(x = population)) +
  geom_histogram(
    bins = 30,
    fill = "steelblue",
    colour = "black"
  ) +
  labs(
    title = "Distribution of DA Populations",
    x = "Count population",
    y = "Number of Dissemination Areas"
  )
```

![](aspatial-eda2_files/figure-gfm/unnamed-chunk-3-1.png)<!-- -->

Summary statistics for population DENSITY:

``` r
summary(mapData$pd_rounded_1)
```

    ##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
    ##       0    2523    4736    7756    8454  296170

Calculating natural breaks ranges for 5 classes:

``` r
nb5_pd <- classIntervals(mapData$pd_rounded_1, n = 5, style = 'jenks')
nb5_pd$brks
```

    ## [1]      0   8759  26342  54097 110240 296170

So natural breaks class ranges should be:

- 0 to 4459,
- 4460 to 10662,
- 10663 to 22020,
- 22021 to 53348,
- 53349 to 296170

Units: people per unit square kilometre.

Note: map 1 choropleth is classed by population DENSITY, but its popups
show count population.

## For elevation

Elevation distribution visualised via histogram:

``` r
ggplot(mapData, aes(x = elevation)) +
  geom_histogram(
    bins = 30,
    fill = "steelblue",
    colour = "black"
  ) +
  labs(
    title = "Distribution of DA Elevations",
    x = "Elevation (metres above mean sea level)",
    y = "Number of Dissemination Areas"
  )
```

![](aspatial-eda2_files/figure-gfm/unnamed-chunk-6-1.png)<!-- -->

There is a spike in DAs with exactly 255. Are DAs with no elevation data
categorised as NA or 255?

``` r
sum(is.na(mapData$elevation))
```

    ## [1] 0

``` r
sum(mapData$elevation == 255)
```

    ## [1] 36

So no DA has an elevation of NA, but 255 is unlikely to be a true
elevation reading. I will account for this in the choropleth symbology
on the map.

From looking at the data table, I can see that the DA with the highest
actual elevation value is 247.

Calculating natural breaks ranges for 5 classes:

``` r
nb5_elevation <- classIntervals(mapData$elevation, n = 5, style = 'jenks')
nb5_elevation$brks
```

    ## [1]   0  29  69 112 186 255

So natural breaks class ranges should be:

- 0 to 29,
- 30 to 69,
- 70 to 112,
- 113 to 186,
- 187 to 247 (originally 187 to 255)

units: metres above mean sea level.

In the map code, I will assign a specific colour value for DAs with an
elevation of 255.
