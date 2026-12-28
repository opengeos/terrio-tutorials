---
description: "Four pieces of an aerial image must end up as a web map: join them, check nothing was lost and publish the result with terrio. You will build a mosaic, compare it with the original, reproject to Web Mercator, write a Cloud Optimized GeoTIFF and cut web tiles with a viewer page."
image: https://i.ytimg.com/vi/V5cTkT9rU-w/maxresdefault.jpg
---

# From image mosaic to web map

<div class="video-embed">
  <iframe src="https://www.youtube-nocookie.com/embed/V5cTkT9rU-w" title="From image mosaic to web map with terrio" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

[Module 8: Case studies](index.md) · Lesson 8.5 · 4:15 · 2026-12-25 · [Watch on YouTube](https://youtu.be/V5cTkT9rU-w)

Four pieces of an aerial image must end up as a web map: join them, check nothing was lost and publish the result with terrio. You will build a mosaic, compare it with the original, reproject to Web Mercator, write a Cloud Optimized GeoTIFF and cut web tiles with a viewer page.

## In this video

- The case: four pieces of an aerial image that must end up as a web map
- First, look at one piece: its size, coordinate system and bands
- The next piece has another origin, but the same pixel size
- Before joining them, check reads each file in full, to catch cut copies
- All four pieces are sound, so we can join them
- A first try as VRT: mosaic writes only an index, without copying pixels
- The index is plain text: it says which part of each piece goes where
- It takes almost no space, so it is a cheap way to review the result
- The index reads like any raster: info shows the full extent
- Happy with the preview, we write a single GeoTIFF
- Was anything lost? compare sets it against the original image
- Four differences: read which ones they are before worrying
- They are color and mask labels, and the differing pixels are zero
- The fourth band is near infrared: for the web we keep only the first three
- Web maps use Web Mercator, so warp reprojects the image
- The result is measured in metres, with square pixels
- For publishing we want a COG, so first we ask whether this is one
- It is not: convert writes a compressed Cloud Optimized GeoTIFF
- Compression does not change the pixels, and compare confirms it
- The COG carries reduced views, which make zooming out fast
- Validation now passes: the file is ready to be read by byte ranges
- For a map with no raster server we cut tiles, starting with a dry run
- tile writes the tiles and adds a viewer page built with Leaflet
- The folder is organized by zoom level, column and row
- At level 14, the farthest, a single tile holds the whole area
- At level 17, the closest, the tiles show roofs and streets
- The viewer page already points at those tiles: just publish the folder
- We deliver two things: the COG for analysts and the map folder for the web
- From four pieces to a web map, checking every step along the way

## Data and credits

La Candelaria, Bogotá. The 2025 orthophoto, from the open map services of Catastro Bogotá (queried 18 Dec 2026). The orthophoto was downloaded from the open ImageServer and cropped. Catastro Bogotá (UAECD) data: CC BY 4.0 (<https://creativecommons.org/licenses/by/4.0/>), processed for this series.

Orthophoto 2025 (Catastro Bogotá): <https://serviciosgis.catastrobogota.gov.co/image/rest/services/imagenesfunciones/orthourbana2025funcion/ImageServer>

Thanks to UAECD (Bogotá Cadastre) for making these data open.

Made by Jose Gregorio Rincon, GIS Developer.<br>
LinkedIn: <https://www.linkedin.com/in/jgregoriorincon><br>
GitHub: <https://github.com/jgregoriorincon>
{ .made-by }
