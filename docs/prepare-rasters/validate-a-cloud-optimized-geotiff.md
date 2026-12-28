---
description: "Validate a Cloud Optimized GeoTIFF and understand its errors and warnings. You will find why a GeoTIFF fails the check, convert it and read the report until it passes."
image: https://i.ytimg.com/vi/nfxr2VcMDV8/maxresdefault.jpg
---

# Validate a Cloud Optimized GeoTIFF

<div class="video-embed">
  <iframe src="https://www.youtube-nocookie.com/embed/nfxr2VcMDV8" title="Validate a Cloud Optimized GeoTIFF with terrio" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

[Module 4: Prepare rasters](index.md) · Lesson 4.9 · 0:50 · 2026-12-23 · [Watch on YouTube](https://youtu.be/nfxr2VcMDV8)

Validate a Cloud Optimized GeoTIFF and understand its errors and warnings. You will find why a GeoTIFF fails the check, convert it and read the report until it passes.

## In this video

- validate-cog tells why this GeoTIFF is not a COG
- In JSON: errors, warnings and internal offsets
- convert rewrites it as a compressed COG
- Now it passes and the status is 0
- The details show the overviews that were created
- Without overviews it is valid, but warns
- With --strict that warning counts as an error
- Once it passes the gdal profile, the file is ready

## Data and credits

La Candelaria, Bogotá. Terrain, from the open map services of Catastro Bogotá (queried 18 Dec 2026). The terrain is not a survey: it was interpolated for this series from UAECD contour lines. Catastro Bogotá (UAECD) data: CC BY 4.0 (<https://creativecommons.org/licenses/by/4.0/>), processed for this series.

Contour lines, source of the terrain (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/16>

Thanks to UAECD (Bogotá Cadastre) for making these data open.

Made by Jose Gregorio Rincon, GIS Developer.<br>
LinkedIn: <https://www.linkedin.com/in/jgregoriorincon><br>
GitHub: <https://github.com/jgregoriorincon>
{ .made-by }
