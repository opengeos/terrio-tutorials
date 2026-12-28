---
description: "How much of the downtown neighbourhoods is vegetation? Answer it from an aerial image with near infrared and the neighbourhood boundaries, using terrio. You will compute NDVI, choose a threshold, get the percentage for each neighbourhood and turn the green areas into polygons."
image: https://i.ytimg.com/vi/RhZ74XCo-fk/maxresdefault.jpg
---

# Where is the vegetation downtown? NDVI

<div class="video-embed">
  <iframe src="https://www.youtube-nocookie.com/embed/RhZ74XCo-fk" title="Where is the vegetation downtown? NDVI with terrio" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

[Module 8: Case studies](index.md) · Lesson 8.3 · 4:50 · 2026-12-25 · [Watch on YouTube](https://youtu.be/RhZ74XCo-fk)

How much of the downtown neighbourhoods is vegetation? Answer it from an aerial image with near infrared and the neighbourhood boundaries, using terrio. You will compute NDVI, choose a threshold, get the percentage for each neighbourhood and turn the green areas into polygons.

## In this video

- The question
- Look at the image: info
- Clip to the neighbourhoods: warp
- Separate two bands: translate
- The NDVI index: calc
- Read the result: info --stats
- See it in color
- Pick a threshold: calc where
- Try another cut-off
- The percentage
- By neighbourhood: zonal-stats
- Rank them: sql
- How much the photo covers
- To polygons: polygonize
- Keep the green: sql
- The answer

## Data and credits

La Candelaria, Bogotá. Cadastral sectors and the 2025 orthophoto, from the open map services of Catastro Bogotá (queried 18 Dec 2026). The orthophoto was downloaded from the open ImageServer and cropped. Catastro Bogotá (UAECD) data: CC BY 4.0 (<https://creativecommons.org/licenses/by/4.0/>), processed for this series.

Cadastral sectors (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/3><br>
Orthophoto 2025 (Catastro Bogotá): <https://serviciosgis.catastrobogota.gov.co/image/rest/services/imagenesfunciones/orthourbana2025funcion/ImageServer>

Thanks to UAECD (Bogotá Cadastre) for making these data open.

Made by Jose Gregorio Rincon, GIS Developer.<br>
LinkedIn: <https://www.linkedin.com/in/jgregoriorincon><br>
GitHub: <https://github.com/jgregoriorincon>
{ .made-by }
