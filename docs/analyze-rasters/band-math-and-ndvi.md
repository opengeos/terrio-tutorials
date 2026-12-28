---
description: "Band math with calc: compute NDVI from an orthophoto and map the vegetation. You will compute a vegetation index from the red and infrared bands, classify it and paint it over the photo."
image: https://i.ytimg.com/vi/JGdz8Pbvdm0/maxresdefault.jpg
---

# Band math and NDVI

<div class="video-embed">
  <iframe src="https://www.youtube-nocookie.com/embed/JGdz8Pbvdm0" title="Band math and NDVI with terrio" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

[Module 5: Analyze rasters](index.md) · Lesson 5.1 · 0:49 · 2026-12-23 · [Watch on YouTube](https://youtu.be/JGdz8Pbvdm0)

Band math with calc: compute NDVI from an orthophoto and map the vegetation. You will compute a vegetation index from the red and infrared bands, classify it and paint it over the photo.

## In this video

- Vegetation is bright in infrared and dark in red
- From those two bands, calc writes the NDVI index
- The result ranges from minus 0.82 to 1
- With a colour ramp, the green areas stand out
- where sets to one the pixels above 0.2
- With two inputs you can paint vegetation onto the photo
- allBands applies the formula to every band: a negative
- The same math does other jobs too: here it darkens the image

## Data and credits

La Candelaria, Bogotá. Terrain and the 2025 orthophoto, from the open map services of Catastro Bogotá (queried 18 Dec 2026). The terrain is not a survey: it was interpolated for this series from UAECD contour lines. The orthophoto was downloaded from the open ImageServer and cropped. Catastro Bogotá (UAECD) data: CC BY 4.0 (<https://creativecommons.org/licenses/by/4.0/>), processed for this series.

Contour lines, source of the terrain (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/16><br>
Orthophoto 2025 (Catastro Bogotá): <https://serviciosgis.catastrobogota.gov.co/image/rest/services/imagenesfunciones/orthourbana2025funcion/ImageServer>

Thanks to UAECD (Bogotá Cadastre) for making these data open.

Made by Jose Gregorio Rincon, GIS Developer.<br>
LinkedIn: <https://www.linkedin.com/in/jgregoriorincon><br>
GitHub: <https://github.com/jgregoriorincon>
{ .made-by }
