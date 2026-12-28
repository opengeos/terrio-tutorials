---
description: "A first tour of terrio with real data from La Candelaria, Bogotá: inspect, convert, filter, reproject and make a Cloud Optimized GeoTIFF. You will turn a street layer into a GeoPackage, keep only the rows and fields you need, and shrink a terrain raster."
image: https://i.ytimg.com/vi/c_NSkPhJ0mU/maxresdefault.jpg
---

# Your first tour of geospatial data

<div class="video-embed">
  <iframe src="https://www.youtube-nocookie.com/embed/c_NSkPhJ0mU" title="Your first tour of geospatial data with terrio" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

[Module 1: Get started](index.md) · Lesson 1.4 · 0:55 · 2026-12-23 · [Watch on YouTube](https://youtu.be/c_NSkPhJ0mU)

A first tour of terrio with real data from La Candelaria, Bogotá: inspect, convert, filter, reproject and make a Cloud Optimized GeoTIFF. You will turn a street layer into a GeoPackage, keep only the rows and fields you need, and shrink a terrain raster.

## In this video

- info reports format, geometry, feature count and coordinate system
- convert writes a GeoPackage: the extension decides the format
- The new file keeps all 666 streets and their fields
- While converting, you can filter rows and pick fields
- That leaves 300 calles, with their name and length
- With --t-srs it reprojects on the way, here to Web Mercator
- The extent is now in metres instead of degrees
- info summarizes rasters too: size, pixel size and nodata
- And convert makes it a compressed COG, much smaller

## Data and credits

La Candelaria, Bogotá. Streets and terrain, from the open map services of Catastro Bogotá (queried 18 Dec 2026). The terrain is not a survey: it was interpolated for this series from UAECD contour lines. Catastro Bogotá (UAECD) data: CC BY 4.0 (<https://creativecommons.org/licenses/by/4.0/>), processed for this series.

Streets (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/9><br>
Contour lines, source of the terrain (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/16>

Thanks to UAECD (Bogotá Cadastre) for making these data open.

Made by Jose Gregorio Rincon, GIS Developer.<br>
LinkedIn: <https://www.linkedin.com/in/jgregoriorincon><br>
GitHub: <https://github.com/jgregoriorincon>
{ .made-by }
