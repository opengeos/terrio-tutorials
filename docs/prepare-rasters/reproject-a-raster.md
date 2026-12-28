---
description: "Reproject a raster with warp: target system, pixel size, resampling, extent and cutline. You will move a terrain raster to metres, choose the pixel size and cut it to your study area."
image: https://i.ytimg.com/vi/gYLrbRD7yTA/maxresdefault.jpg
---

# Reproject a raster

<div class="video-embed">
  <iframe src="https://www.youtube-nocookie.com/embed/gYLrbRD7yTA" title="Reproject a raster with terrio" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

[Module 4: Prepare rasters](index.md) · Lesson 4.5 · 0:51 · 2026-12-23 · [Watch on YouTube](https://youtu.be/gYLrbRD7yTA)

Reproject a raster with warp: target system, pixel size, resampling, extent and cutline. You will move a terrain raster to metres, choose the pixel size and cut it to your study area.

## In this video

- warp takes it to metres, in Colombia's national grid
- info confirms the new system and pixels of about 22 metres
- With tr you ask for the pixel size: here, 100 metres
- When enlarging, nearest neighbour leaves blocks
- Bilinear and cubic smooth the transition
- te crops to an extent in target coordinates
- ts sets the size in pixels; with zero, the height is computed
- With cutline only your area remains; magenta means no data

## Data and credits

La Candelaria, Bogotá. Cadastral sectors and terrain, from the open map services of Catastro Bogotá (queried 18 Dec 2026). The terrain is not a survey: it was interpolated for this series from UAECD contour lines. Catastro Bogotá (UAECD) data: CC BY 4.0 (<https://creativecommons.org/licenses/by/4.0/>), processed for this series.

Cadastral sectors (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/3><br>
Contour lines, source of the terrain (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/16>

Thanks to UAECD (Bogotá Cadastre) for making these data open.

Made by Jose Gregorio Rincon, GIS Developer.<br>
LinkedIn: <https://www.linkedin.com/in/jgregoriorincon><br>
GitHub: <https://github.com/jgregoriorincon>
{ .made-by }
