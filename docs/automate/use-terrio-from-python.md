---
description: "Use terrio from Python: rasters as NumPy arrays, vector layers as columns or dictionaries, and conversions. You will read a raster into NumPy, save the result and reproject a vector layer from your code."
image: https://i.ytimg.com/vi/RkjJjjFogKs/maxresdefault.jpg
---

# Use terrio from Python

<div class="video-embed">
  <iframe src="https://www.youtube-nocookie.com/embed/RkjJjjFogKs" title="Use terrio from Python" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

[Module 7: Automate](index.md) · Lesson 7.3 · 0:49 · 2026-12-23 · [Watch on YouTube](https://youtu.be/RkjJjjFogKs)

Use terrio from Python: rasters as NumPy arrays, vector layers as columns or dictionaries, and conversions. You will read a raster into NumPy, save the result and reproject a vector layer from your code.

## In this video

- open\_raster reads the raster header
- read returns a NumPy array
- Compute on it and save it as a GeoTIFF
- open\_vector gives the layers and their fields
- columns hands over attributes by field
- to\_crs reprojects and write\_vector saves
- convert does the same as the command
- And each feature reaches your code as a dictionary

## Data and credits

La Candelaria, Bogotá. Lots, cadastral sectors and terrain, from the open map services of Catastro Bogotá (queried 18 Dec 2026). Lot use: UAECD official lot layer. The terrain is not a survey: it was interpolated for this series from UAECD contour lines. Catastro Bogotá (UAECD) data: CC BY 4.0 (<https://creativecommons.org/licenses/by/4.0/>), processed for this series.

Lots (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/19><br>
Buildings, floors per lot (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/7><br>
Cadastral sectors (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/3><br>
Lot use, official layer (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/catastro/lote/MapServer><br>
Heritage lots (Culture Secretariat): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/recreaciondeporte/bienesinterescultural/MapServer/1><br>
Contour lines, source of the terrain (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/16>

Thanks to UAECD (Bogotá Cadastre) and the Culture, Recreation and Sport Secretariat (SCRD) for making these data open.

Made by Jose Gregorio Rincon, GIS Developer.<br>
LinkedIn: <https://www.linkedin.com/in/jgregoriorincon><br>
GitHub: <https://github.com/jgregoriorincon>
{ .made-by }
