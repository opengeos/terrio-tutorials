---
description: "Turn rasters into polygons or points, and burn vector layers back into rasters. You will convert a raster to polygons and points, and burn lots and streets back into a grid."
image: https://i.ytimg.com/vi/e_rmz2RYG5E/maxresdefault.jpg
---

# Raster to vector and back

<div class="video-embed">
  <iframe src="https://www.youtube-nocookie.com/embed/e_rmz2RYG5E" title="Raster to vector and back with terrio" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

[Module 5: Analyze rasters](index.md) · Lesson 5.9 · 0:49 · 2026-12-23 · [Watch on YouTube](https://youtu.be/e_rmz2RYG5E)

Turn rasters into polygons or points, and burn vector layers back into rasters. You will convert a raster to polygons and points, and burn lots and streets back into a grid.

## In this video

- You can name the field and the layer
- rasterize does the reverse: here, the floors of each lot
- With burn you write a fixed value
- like copies the grid of another raster
- With at, every pixel touched by a line is included
- as-features produces one point per pixel
- Or one square per cell, with its row and column
- And in CSV, each value comes with its coordinates

## Data and credits

La Candelaria, Bogotá. Lots, streets and terrain, from the open map services of Catastro Bogotá (queried 18 Dec 2026). Lot use: UAECD official lot layer. The terrain is not a survey: it was interpolated for this series from UAECD contour lines. Catastro Bogotá (UAECD) data: CC BY 4.0 (<https://creativecommons.org/licenses/by/4.0/>), processed for this series.

Lots (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/19><br>
Buildings, floors per lot (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/7><br>
Cadastral sectors (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/3><br>
Lot use, official layer (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/catastro/lote/MapServer><br>
Heritage lots (Culture Secretariat): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/recreaciondeporte/bienesinterescultural/MapServer/1><br>
Streets (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/9><br>
Contour lines, source of the terrain (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/16>

Thanks to UAECD (Bogotá Cadastre) and the Culture, Recreation and Sport Secretariat (SCRD) for making these data open.

Made by Jose Gregorio Rincon, GIS Developer.<br>
LinkedIn: <https://www.linkedin.com/in/jgregoriorincon><br>
GitHub: <https://github.com/jgregoriorincon>
{ .made-by }
