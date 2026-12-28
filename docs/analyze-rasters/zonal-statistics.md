---
description: "Compute statistics per area with zonal-stats: mean, median, percentiles and fractional coverage. You will add the mean height and other statistics to each neighbourhood and map the result."
image: https://i.ytimg.com/vi/Yb0c9veyYrM/maxresdefault.jpg
---

# Zonal statistics

<div class="video-embed">
  <iframe src="https://www.youtube-nocookie.com/embed/Yb0c9veyYrM" title="Zonal statistics with terrio" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

[Module 5: Analyze rasters](index.md) · Lesson 5.10 · 0:49 · 2026-12-23 · [Watch on YouTube](https://youtu.be/Yb0c9veyYrM)

Compute statistics per area with zonal-stats: mean, median, percentiles and fractional coverage. You will add the mean height and other statistics to each neighbourhood and map the result.

## In this video

- zonal-stats adds the statistics as new fields
- With stats you choose: min, mean and max per area
- Median and percentiles work too
- prefix changes the column names
- all-touched counts every pixel the polygon touches
- fractional weighs each pixel by the covered area
- Several rasters in one pass: mean and high fraction
- Now you have a map of mean height by neighbourhood

## Data and credits

La Candelaria, Bogotá. Cadastral sectors and terrain, from the open map services of Catastro Bogotá (queried 18 Dec 2026). The terrain is not a survey: it was interpolated for this series from UAECD contour lines. Catastro Bogotá (UAECD) data: CC BY 4.0 (<https://creativecommons.org/licenses/by/4.0/>), processed for this series.

Cadastral sectors (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/3><br>
Contour lines, source of the terrain (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/16>

Thanks to UAECD (Bogotá Cadastre) for making these data open.

Made by Jose Gregorio Rincon, GIS Developer.<br>
LinkedIn: <https://www.linkedin.com/in/jgregoriorincon><br>
GitHub: <https://github.com/jgregoriorincon>
{ .made-by }
