# Sample Data for Plenum Atlas

These CSV files are ready to import into the [Plenum Atlas Online Demo](https://pixelplenum.com/atlas-demo/index.html) or the desktop app. Each file is UTF-8 encoded with comma separators.

## Files

### world-population-2024.csv
World population by country (40 countries) with ISO codes and continent.

**Try this:** Load into Atlas and add a **Choropleth** layer — map `Population` to the world map for an instant color-coded overview. Then add a **Dashboard Window** with a bar chart to compare the top 10.

### european-gdp.csv
GDP data for 33 European countries: total GDP, GDP per capita, and EU membership.

**Try this:** Create a **Choropleth** layer with `GDP_Per_Capita_USD` to see wealth distribution across Europe. Use the `EU_Member` column as a category filter to compare EU vs. non-EU countries.

### global-co2-emissions.csv
CO2 emissions for 35 countries with per-capita values.

**Try this:** Add a **Bubble** layer using `CO2_MtCO2` for bubble size and `Per_Capita_tCO2` for color — instantly see which countries emit the most in total vs. per person.

### city-coordinates.csv
40 major cities worldwide with latitude, longitude, category, and population.

**Try this:** Load this into Atlas and create a **Point** layer or **Bubble** layer using the `Latitude` and `Longitude` columns. Size bubbles by `Population_Million` to see the world's megacities at a glance.

## Tips

- All files include ISO country codes (2-letter and 3-letter) for automatic matching with Atlas's built-in geodata
- The `Continent` and `Category` columns work great with Atlas's filter system
- Combine multiple datasets: load population data as a Choropleth base layer, then overlay city coordinates as a Point layer
