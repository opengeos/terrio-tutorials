---
description: "Join several raster pieces into one, as a GeoTIFF or a lightweight VRT. You will merge six pieces back into one image, check that the pixels match and build a light virtual version."
image: https://i.ytimg.com/vi/kHd-72hHEYw/maxresdefault.jpg
---

# Mosaic several rasters

<div class="video-embed">
  <iframe src="https://www.youtube-nocookie.com/embed/kHd-72hHEYw" title="Mosaic several rasters with terrio" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

[Module 4: Prepare rasters](index.md) · Lesson 4.6 · 0:49 · 2026-12-23 · [Watch on YouTube](https://youtu.be/kHd-72hHEYw)

Join several raster pieces into one, as a GeoTIFF or a lightweight VRT. You will merge six pieces back into one image, check that the pixels match and build a light virtual version.

## In this video

- mosaic joins them into a single GeoTIFF
- compare exits with zero: pixels match the original
- With a VRT output, only a text index is written
- It weighs far less and reads like any raster
- Inputs can come from a file, using the at sign
- Or from a wildcard in quotes
- Where there is no input, the dstnodata value remains
- With separate, each input gets its own band

## Data and credits

La Candelaria, Bogotá. Terrain, from the open map services of Catastro Bogotá (queried 18 Dec 2026). The terrain is not a survey: it was interpolated for this series from UAECD contour lines. Catastro Bogotá (UAECD) data: CC BY 4.0 (<https://creativecommons.org/licenses/by/4.0/>), processed for this series.

Contour lines, source of the terrain (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/16>

Thanks to UAECD (Bogotá Cadastre) for making these data open.

Made by Jose Gregorio Rincon, GIS Developer.<br>
LinkedIn: <https://www.linkedin.com/in/jgregoriorincon><br>
GitHub: <https://github.com/jgregoriorincon>
{ .made-by }
