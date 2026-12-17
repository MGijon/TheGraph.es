---
title: 'Representing geographical information with QGIS and Python'
date: '2018-11-10'
kind: workshop
event: 'Citython Barcelona 2018'
location: 'Barcelona, Spain'
eventUrl: 'https://carnetbarcelona.com/citython/2018barcelona/'
codeUrl: 'https://github.com/MGijon/Citython/tree/master/Representing%20geographical%20information%20throught%20QGis%20and%20Python%20(with%20Roberto%20Rejano%20Arias)'
image: '/images/citython-2018-qgis-python/neighbourhoods-per-district.png'
tags:
  - GIS
  - QGIS
  - Python
  - pandas
  - Open Data
showOnHome: false
related:
  - speak/a-guided-introduction-to-github-and-gitkraken-2018-11-10
description: 'A 30-minute hands-on TechPill at Citython Barcelona 2018, given with Roberto Rejano Arias: mapping Barcelona open data in QGIS, analysing it with pandas, and bringing the results back to the map.'
---

A TechPill (a short, hands-on training session) at [Citython Barcelona 2018](https://carnetbarcelona.com/citython/2018barcelona/), given together with Roberto Rejano Arias. Held at Ca l'Alier in Poblenou as part of Barcelona City Council's Smart City Week, the hackathon asked teams to propose strategies for the most overcrowded tourist spaces in Barcelona's historic centre, so almost every project needed to put data on a map. This session showed how to combine a GIS tool with Python to do that.

<figure>
  <div style="position: relative; aspect-ratio: 16 / 9">
    <iframe
      src="https://www.youtube-nocookie.com/embed/FVs_uiwgeZk"
      title="Citython Barcelona 2018, event video by CARNET Barcelona"
      style="position: absolute; inset: 0; width: 100%; height: 100%; border: 0; border-radius: 0.5rem"
      loading="lazy"
      allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
      allowfullscreen
    ></iframe>
  </div>
  <figcaption>The event, in CARNET Barcelona's <a href="https://www.youtube.com/watch?v=FVs_uiwgeZk">video of Citython Barcelona 2018</a>.</figcaption>
</figure>

## The QGIS project

We prepared a [QGIS](https://qgis.org) project of Barcelona that teams could reuse as a starting point. Its layers included:

- districts, neighbourhoods and city blocks;
- population density and household income distribution;
- tourist housing use and land use;
- markets, and points that need critical maintenance;
- when each building was constructed, grouped by period up to 2018;
- the terrain (a digital elevation model and topography), over an OpenStreetMap base map.

## The round trip: QGIS → Python → QGIS

QGIS is great for exploring and presenting spatial data, while Python is better for computing new variables. The [notebook](<https://github.com/MGijon/Citython/blob/master/Representing%20geographical%20information%20throught%20QGis%20and%20Python%20(with%20Roberto%20Rejano%20Arias)/Python.ipynb>) walks through the loop between them, using 2011 population figures for Barcelona's 73 neighbourhoods taken from the QGIS project:

1. **Load the data** with pandas and check its structure: neighbourhood, district, men, women, total population, area and density.
2. **Explore it.** Nou Barris has the most neighbourhoods (13) and Les Corts the fewest (3):

   ![Bar chart of the number of neighbourhoods in each of Barcelona's 10 districts, from 13 in Nou Barris down to 3 in Les Corts](/images/citython-2018-qgis-python/neighbourhoods-per-district.png)

3. **Create a new variable:** the ratio of men to women in each neighbourhood. Across the city it averages 0.91, ranging from 0.80 in Montbau to 1.22 in el Raval, and only 9 neighbourhoods have more men than women.

   ![Histogram of the men-to-women ratio across neighbourhoods, concentrated around 0.9 with a long tail up to 1.2](/images/citython-2018-qgis-python/men-women-ratio.png)

4. **Export the result** to a CSV file and load it back into QGIS, joined to the neighbourhood layer, to map the new variable.

The QGIS project, data and notebook are available on [GitHub](<https://github.com/MGijon/Citython/tree/master/Representing%20geographical%20information%20throught%20QGis%20and%20Python%20(with%20Roberto%20Rejano%20Arias)>).

More about the event: the [listing on hackathon.com](https://www.hackathon.com/event/citython-barcelona-2018-50731776108) and the [announcement by the Barcelona School of Informatics (FIB, UPC)](https://www.fib.upc.edu/es/noticias/citython-barcelona-2018), in Spanish.
