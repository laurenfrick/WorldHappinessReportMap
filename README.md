# World Happiness Report 2022 Interactive Map

An interactive web map of World Happiness Report composite scores by country, with linked charts showing each country's score components and its trend from 2015 to 2022.

**Live map:** `https://github.com/laurenfrick/WorldHappinessReportMap`

* **Author:** Lauren Frick
* **Course:** GEOG 585, Penn State Geospatial Programming and Web Map Development Graduate Certificate
* **Originally submitted:** July 19, 2022

## Technologies

* [Leaflet](https://leafletjs.com/) for the web map
* [Plotly.js](https://plotly.com/javascript/) for the line and pie charts
* [Bootstrap 2.x](https://getbootstrap.com/2.3.2/) (CSS only) for page layout
* GeoJSON for the thematic data
* QGIS and TileMill for data preparation and the original custom basemap

## Data sources

* [World Happiness Report data](https://worldhappiness.report/data/) (annual comma-delimited files, 2015-2022), based on the Gallup World Poll and other national statistics
* [Natural Earth](https://www.naturalearthdata.com/) country boundary and ocean shapefiles
* Basemap tiles in the current version: [CARTO](https://carto.com/basemaps/) (Positron, no labels), using data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright)

## Repository structure

```
index.html                    Map page and application code
style.css                     Page styles
data/whr\_2015\_2022.geojson    Country boundaries joined to WHR data, 2015-2022
images/comp2022.png           Map legend
```

## Running locally

The page loads its data with `fetch()`, so it must be served over HTTP rather than opened directly from disk:

```
python -m http.server 8000
```

Then open `http://localhost:8000/`.

## Project writeup

### Purpose

For my final project, I created a map of World Happiness Report scores. The World Happiness Report describes overall quality of life in a composite index made up of six parts: GDP, Life Expectancy, Freedom, Generosity, Social Support, and Perceptions of Corruption. It gathers nationally published statistics and combines them with qualitative survey data from the Gallup World Poll each year. My map is intended for exploratory analysis of the geographic and temporal trends in quality of life to inform decisions about economic development policy.

Traditionally, development economists have focused on Gross Domestic Product (GDP), which is the value of a country's economic output in dollars, as the sole measure of success for development policies. Recently, social scientists have been seeking to describe economic development in terms of improvements in health and other social factors to support more sustainable development practices.

### Basemap

The original map used a custom tiled basemap. Because the thematic data is at the country level, a simple ocean and light gray world country boundary basemap provides enough context without distracting from the thematic data. I sourced the oceans and country shapefiles from Natural Earth, an open geospatial data website. I imported the shapefiles into TileMill and symbolized them based on symbology I developed in QGIS. I generated the tiles and hosted them in my Penn State web space using the workflow from lesson 5.

*Update:* Those tiles were hosted on university infrastructure that is no longer available to me, so this version uses the CARTO light basemap without labels, which serves the same purpose.

### Thematic data

The thematic layer displays the World Happiness Report scores for each country in 2022. I downloaded comma-delimited files of the World Happiness Report data for each year directly from the WHR website, then processed the data into a single longitudinal dataset. I joined the longitudinal WHR data to the country shapefile from Natural Earth in QGIS and exported the joined data as GeoJSON, as described in lesson 7. I chose to host my thematic data as GeoJSON for several reasons. The data is static and does not require any updates or editing capability. There are relatively few features, so the responsiveness for drawing on the client side is not a significant concern. The GeoJSON format allows access to the feature attributes, which are the main focus of the website.

*Data notes:*

* In this file, a value of `0` marks a missing value. Of the 253 features, 147 have a 2022 composite score. The rest (mostly territories and countries not surveyed) are drawn in gray and labeled "No Data" in the interface.
* For this repository, the original GeoJSON (about 10 MB) was reduced to about 2.3 MB by simplifying boundaries (Douglas-Peucker, 0.01 degree tolerance) and rounding coordinates to four decimal places. All attributes were kept.

### Symbology

To visually display the geographic trends in quality of life, I symbolized the thematic layer by the composite WHR score for each country in 2022. Yellow is the highest score, greater than 7 out of a possible 10, and black is the lowest score, ranging from 2.4 to 3. This choropleth symbology allows users to quickly identify that the highest scores tend to be concentrated around Europe and North America, where countries are wealthier. Poorer countries in the global south and countries experiencing conflict tend to score lower.

!\[Map legend](images/comp2022.png)

### Interactivity

Interactive elements of the map provide additional information about the country's WHR score. Clicking on a country produces a summary of the country's composite score and rank in 2022. On the right side, a line chart shows the trend in the country's composite score since 2015 to show how quality of life in the country has changed over time. The pie chart below it breaks down the composite score for the country by each of the index components. Hovering over the charts provides more information about the raw value of the index component and how much that component contributes to the country's overall score. This supports a more nuanced understanding of the differences between countries.

I produced these charts using an open-source library called Plotly. Plotly supports several coding languages, including Python and JavaScript, and it can be used to create a variety of different charts. I accessed the Plotly library through a Content Delivery Network. To create the charts, I retrieved the feature attributes from the selected feature in the map and saved them as variables. I then passed the variables as lists to the different Plotly charts to generate the charts on the fly. This approach eliminated the need to produce charts for each country and serve them out as image files prior to publishing the map.

