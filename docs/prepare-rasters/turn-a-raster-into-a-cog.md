---
description: "Turn a GeoTIFF into a Cloud Optimized GeoTIFF and compare compression options. You will compare lossless and lossy compression and keep a file that is still a valid COG."
image: https://i.ytimg.com/vi/xanBa-KXleY/maxresdefault.jpg
---

# Turn a raster into a COG

<div class="video-embed">
  <iframe src="https://www.youtube-nocookie.com/embed/xanBa-KXleY" title="Turn a raster into a COG with terrio" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

[Module 4: Prepare rasters](index.md) · Lesson 4.8 · 0:49 · 2026-12-23 · [Watch on YouTube](https://youtu.be/xanBa-KXleY)

Turn a GeoTIFF into a Cloud Optimized GeoTIFF and compare compression options. You will compare lossless and lossy compression and keep a file that is still a valid COG.

## In this video

- With -f COG and DEFLATE it is optimized and smaller
- The COG carries overviews for zoomed-out viewing
- You choose the compression: compare the sizes
- ZSTD is lossless: compare finds no differences
- PREDICTOR=3 helps a lot with floating point values
- LERC allows a maximum error and shrinks it even more
- In exchange pixels change, by about 0.1 at most
- Pick your own tile size and it is still a valid COG

## Data and credits

La Candelaria, Bogotá. Terrain, from the open map services of Catastro Bogotá (queried 18 Dec 2026). The terrain is not a survey: it was interpolated for this series from UAECD contour lines. Catastro Bogotá (UAECD) data: CC BY 4.0 (<https://creativecommons.org/licenses/by/4.0/>), processed for this series.

Contour lines, source of the terrain (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/16>

Thanks to UAECD (Bogotá Cadastre) for making these data open.

Made by Jose Gregorio Rincon, GIS Developer.<br>
LinkedIn: <https://www.linkedin.com/in/jgregoriorincon><br>
GitHub: <https://github.com/jgregoriorincon>
{ .made-by }
