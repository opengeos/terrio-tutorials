---
description: "Describe the terrain of downtown Bogotá from a grid of elevations with terrio: where it rises, how much and which way it faces. You will make hillshade, slope, aspect, contours and a color elevation map, read heights at places, rank neighbourhoods by slope and compute a viewshed."
image: https://i.ytimg.com/vi/A6smpUzidj8/maxresdefault.jpg
---

# What is the terrain like? Relief analysis

<div class="video-embed">
  <iframe src="https://www.youtube-nocookie.com/embed/A6smpUzidj8" title="What is the terrain like? Relief analysis with terrio" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

[Module 8: Case studies](index.md) · Lesson 8.4 · 3:30 · 2026-12-25 · [Watch on YouTube](https://youtu.be/A6smpUzidj8)

Describe the terrain of downtown Bogotá from a grid of elevations with terrio: where it rises, how much and which way it faces. You will make hillshade, slope, aspect, contours and a color elevation map, read heights at places, rank neighbourhoods by slope and compute a viewshed.

## In this video

- The case: describe the downtown terrain from a grid of elevations
- Elevations go from about 2,584 to 2,737 metres
- Cells are in degrees, so we move to metres before measuring slopes
- Each cell is now ten metres wide, the same unit as the elevations
- Hillshade makes the shape of the land visible
- Changing where the light comes from brings out other hillsides
- Slope says how steep each cell is, in degrees
- The figures give the mean and the maximum slope
- Aspect says which way each slope faces; magenta marks flat ground
- Careful: to the east the height barely changes, a limit of the source data
- For planning, group it into flat, moderate and steep
- The color elevation map uses a small text table
- Contour lines every ten metres
- Each line carries its elevation as an attribute
- How high is each place? sample reads the raster at every point
- The highest places in the area
- And per neighbourhood: the mean slope of each one
- The table ranks neighbourhoods from steepest to flattest
- One last question: what can be seen from a given spot?
- viewshed marks the cells visible from that observer
- Hillshade, slope, aspect, contours, heights and visibility

## Data and credits

La Candelaria, Bogotá. Places (schools, parks, museums and universities), cadastral sectors and terrain, from the open map services of Catastro Bogotá (queried 18 Dec 2026). The terrain is not a survey: it was interpolated for this series from UAECD contour lines. Catastro Bogotá (UAECD) data: CC BY 4.0 (<https://creativecommons.org/licenses/by/4.0/>), processed for this series.

Schools (Education Secretariat): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/educacion/infraestructuraeducativa/MapServer/0><br>
Universities (Education Secretariat): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/educacion/infraestructuraeducativa/MapServer/1><br>
Museums (Culture Secretariat): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/recreaciondeporte/equipamiento/MapServer/6><br>
Parks (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/17><br>
Cadastral sectors (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/3><br>
Contour lines, source of the terrain (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/16>

Thanks to UAECD (Bogotá Cadastre), the Education Secretariat (SED) and the Culture, Recreation and Sport Secretariat (SCRD) for making these data open.

Made by Jose Gregorio Rincon, GIS Developer.<br>
LinkedIn: <https://www.linkedin.com/in/jgregoriorincon><br>
GitHub: <https://github.com/jgregoriorincon>
{ .made-by }
