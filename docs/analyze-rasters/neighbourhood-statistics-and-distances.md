---
description: "Neighbourhood filters and distance maps: smooth, detect edges, measure texture and proximity. You will filter an orthophoto and measure how far every pixel is from a road."
image: https://i.ytimg.com/vi/nuzyv3ZcIyY/maxresdefault.jpg
---

# Neighbourhood statistics and distances

<div class="video-embed">
  <iframe src="https://www.youtube-nocookie.com/embed/nuzyv3ZcIyY" title="Neighbourhood statistics and distances with terrio" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

[Module 5: Analyze rasters](index.md) · Lesson 5.4 · 0:50 · 2026-12-23 · [Watch on YouTube](https://youtu.be/nuzyv3ZcIyY)

Neighbourhood filters and distance maps: smooth, detect edges, measure texture and proximity. You will filter an orthophoto and measure how far every pixel is from a road.

## In this video

- neighbors with a gaussian kernel smooths the image
- The median removes detail and keeps edges better
- The edge1 kernel highlights outlines
- Standard deviation marks the areas with more texture
- For distances, we first rasterize the roads in metres
- proximity measures each pixel's distance to a road
- With maxdist it stops measuring beyond 50 metres
- With a fixed value you get a 20 metre buffer

## Data and credits

La Candelaria, Bogotá. Streets, terrain and the 2025 orthophoto, from the open map services of Catastro Bogotá (queried 18 Dec 2026). The terrain is not a survey: it was interpolated for this series from UAECD contour lines. The orthophoto was downloaded from the open ImageServer and cropped. Catastro Bogotá (UAECD) data: CC BY 4.0 (<https://creativecommons.org/licenses/by/4.0/>), processed for this series.

Streets (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/9><br>
Contour lines, source of the terrain (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/16><br>
Orthophoto 2025 (Catastro Bogotá): <https://serviciosgis.catastrobogota.gov.co/image/rest/services/imagenesfunciones/orthourbana2025funcion/ImageServer>

Thanks to UAECD (Bogotá Cadastre) for making these data open.

Made by Jose Gregorio Rincon, GIS Developer.<br>
LinkedIn: <https://www.linkedin.com/in/jgregoriorincon><br>
GitHub: <https://github.com/jgregoriorincon>
{ .made-by }
