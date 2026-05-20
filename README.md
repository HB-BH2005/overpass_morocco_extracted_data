# Morocco City Data Extraction and Visualization

This notebook demonstrates how to interact with the Overpass API to extract geographical data for cities in Morocco and visualize specific amenities on a map using Folium.

## Table of Contents

1.  [API Overpass](#api-overpass)
2.  [Moroccan Cities Exploration](#moroccan-cities-exploration)
3.  [Data Extraction by City and Category](#data-extraction-by-city-and-category)
4.  [Spatial Representation of Collected Data](#spatial-representation-of-collected-data)

## 1. API Overpass

This section initializes the base URL for the Overpass API, which is used to query OpenStreetMap data.

## 2. Moroccan Cities Exploration

This part of the notebook queries the Overpass API to identify major cities and towns within Morocco. It then displays a list of the found locations.

## 3. Data Extraction by City and Category

Here, the notebook defines a function to extract specific amenity data (e.g., banks) for a given city. It demonstrates how to retrieve detailed information, including names, addresses, opening hours, and coordinates, and saves this data to a CSV file.

## 4. Spatial Representation of Collected Data

This final section visualizes the extracted amenity data on an interactive map using the Folium library. It places markers for each amenity, providing pop-up information on click, and centers the map on the first valid coordinate found.
