---
description: "Read raster values at a pixel or a map position, and save the values of many points. You will ask for the height at a column and line or at a longitude and latitude, one point or many."
image: https://i.ytimg.com/vi/ear3qsB9oDc/maxresdefault.jpg
---

# Read pixel values

<div class="video-embed">
  <iframe src="https://www.youtube-nocookie.com/embed/ear3qsB9oDc" title="Read pixel values with terrio" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

[Module 4: Prepare rasters](index.md) · Lesson 4.1 · 0:51 · 2026-12-23 · [Watch on YouTube](https://youtu.be/ear3qsB9oDc)

Read raster values at a pixel or a map position, and save the values of many points. You will ask for the height at a column and line or at a longitude and latitude, one point or many.

## In this video

- pixel-info reads a value by column and line
- To query by longitude and latitude, assign its CRS
- Now the position is in EPSG:4326: the height in metres
- With -r bilinear it interpolates between neighbouring pixels
- Without -f it answers in GeoJSON
- Or take positions from a point layer and get CSV
- With -o it saves the points and their heights to a GeoPackage
- Off the raster there is no value, and exit status 1 says so

## Data and credits

La Candelaria, Bogotá. Places (schools, parks, museums and universities) and terrain, from the open map services of Catastro Bogotá (queried 18 Dec 2026). The terrain is not a survey: it was interpolated for this series from UAECD contour lines. Catastro Bogotá (UAECD) data: CC BY 4.0 (<https://creativecommons.org/licenses/by/4.0/>), processed for this series.

Schools (Education Secretariat): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/educacion/infraestructuraeducativa/MapServer/0><br>
Universities (Education Secretariat): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/educacion/infraestructuraeducativa/MapServer/1><br>
Museums (Culture Secretariat): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/recreaciondeporte/equipamiento/MapServer/6><br>
Parks (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/17><br>
Contour lines, source of the terrain (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/16>

Thanks to UAECD (Bogotá Cadastre), the Education Secretariat (SED) and the Culture, Recreation and Sport Secretariat (SCRD) for making these data open.

Made by Jose Gregorio Rincon, GIS Developer.<br>
LinkedIn: <https://www.linkedin.com/in/jgregoriorincon><br>
GitHub: <https://github.com/jgregoriorincon>
{ .made-by }
