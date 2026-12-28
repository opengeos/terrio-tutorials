---
description: "Fill holes, remove noise and add transparency to the empty areas of a raster. You will interpolate gaps, remove small patches from a mask and make missing data transparent."
image: https://i.ytimg.com/vi/CpoT9XAoYRs/maxresdefault.jpg
---

# Fill holes and clean up rasters

<div class="video-embed">
  <iframe src="https://www.youtube-nocookie.com/embed/CpoT9XAoYRs" title="Fill holes and clean up rasters with terrio" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

[Module 5: Analyze rasters](index.md) · Lesson 5.3 · 0:49 · 2026-12-23 · [Watch on YouTube](https://youtu.be/CpoT9XAoYRs)

Fill holes, remove noise and add transparency to the empty areas of a raster. You will interpolate gaps, remove small patches from a mask and make missing data transparent.

## In this video

- fill-nodata interpolates it from the edges
- With nearest it copies the closest value
- max-distance limits how far it fills
- A vegetation mask usually carries a lot of noise
- sieve removes patches smaller than the threshold
- With 8, diagonal pixels also count as neighbours
- nodata-to-alpha adds a transparency band
- The alpha band marks in black where data is missing

## Data and credits

La Candelaria, Bogotá. Terrain and the 2025 orthophoto, from the open map services of Catastro Bogotá (queried 18 Dec 2026). The terrain is not a survey: it was interpolated for this series from UAECD contour lines. The orthophoto was downloaded from the open ImageServer and cropped. Catastro Bogotá (UAECD) data: CC BY 4.0 (<https://creativecommons.org/licenses/by/4.0/>), processed for this series.

Contour lines, source of the terrain (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/16><br>
Orthophoto 2025 (Catastro Bogotá): <https://serviciosgis.catastrobogota.gov.co/image/rest/services/imagenesfunciones/orthourbana2025funcion/ImageServer>

Thanks to UAECD (Bogotá Cadastre) for making these data open.

Made by Jose Gregorio Rincon, GIS Developer.<br>
LinkedIn: <https://www.linkedin.com/in/jgregoriorincon><br>
GitHub: <https://github.com/jgregoriorincon>
{ .made-by }
