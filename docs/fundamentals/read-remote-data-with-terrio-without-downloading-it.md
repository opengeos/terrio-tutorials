---
description: "Read a large Cloud Optimized GeoTIFF over HTTPS and fetch only the part you need, without downloading the whole file. You will cut only Bogotá out of a tile stored in the cloud and query it pixel by pixel."
image: https://i.ytimg.com/vi/MJduqjtydKw/maxresdefault.jpg
---

# Read remote data with terrio without downloading it

<div class="video-embed">
  <iframe src="https://www.youtube-nocookie.com/embed/MJduqjtydKw" title="Read remote data with terrio without downloading it" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

[Module 2: Fundamentals](index.md) · Lesson 2.8 · 0:52 · 2026-12-23 · [Watch on YouTube](https://youtu.be/MJduqjtydKw)

Read a large Cloud Optimized GeoTIFF over HTTPS and fetch only the part you need, without downloading the whole file. You will cut only Bogotá out of a tile stored in the cloud and query it pixel by pixel.

## In this video

- info reads the header over HTTPS without downloading the file
- It is a COG, a layout made to be read in pieces
- projwin fetches only Bogota: about 2.5 MB
- The local copy is analysed like any raster
- overview fetches the whole tile at low resolution
- pixel-info queries two points directly in the cloud
- The vsicurl prefix works too: here, La Candelaria
- You read only what you need, even inside a zip

## Data and credits

La Candelaria, Bogotá. Lots, from the open map services of Catastro Bogotá (queried 18 Dec 2026). Lot use: UAECD official lot layer. Catastro Bogotá (UAECD) data: CC BY 4.0 (<https://creativecommons.org/licenses/by/4.0/>), processed for this series.<br>
Elevation: Copernicus DEM GLO-30. © DLR e.V. 2010-2014 and © Airbus Defence and Space GmbH 2014-2018, provided under COPERNICUS by the European Union and ESA; all rights reserved.

Lots (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/19><br>
Buildings, floors per lot (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/7><br>
Cadastral sectors (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/3><br>
Lot use, official layer (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/catastro/lote/MapServer><br>
Heritage lots (Culture Secretariat): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/recreaciondeporte/bienesinterescultural/MapServer/1><br>
Copernicus DEM GLO-30 tile: <https://copernicus-dem-30m.s3.amazonaws.com/Copernicus_DSM_COG_10_N04_00_W075_00_DEM/Copernicus_DSM_COG_10_N04_00_W075_00_DEM.tif>

Thanks to UAECD (Bogotá Cadastre), the Culture, Recreation and Sport Secretariat (SCRD) and the European Union and ESA for making these data open.

Made by Jose Gregorio Rincon, GIS Developer.<br>
LinkedIn: <https://www.linkedin.com/in/jgregoriorincon><br>
GitHub: <https://github.com/jgregoriorincon>
{ .made-by }
