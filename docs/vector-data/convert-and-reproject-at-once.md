---
description: "Convert and reproject in one step, and understand the difference between --t-srs, --s-srs and --a-srs. You will move a layer to a national grid and back, and learn when to declare a system instead of transforming."
image: https://i.ytimg.com/vi/4YFYt8sTRoU/maxresdefault.jpg
---

# Convert and reproject at once

<div class="video-embed">
  <iframe src="https://www.youtube-nocookie.com/embed/4YFYt8sTRoU" title="Convert and reproject at once with terrio" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

[Module 3: Vector data](index.md) · Lesson 3.3 · 0:49 · 2026-12-23 · [Watch on YouTube](https://youtu.be/4YFYt8sTRoU)

Convert and reproject in one step, and understand the difference between --t-srs, --s-srs and --a-srs. You will move a layer to a national grid and back, and learn when to declare a system instead of transforming.

## In this video

- With --t-srs they come out in the national grid, in metres
- The coordinates in the file change, here to MAGNA Bogota
- And the same way you go back to degrees
- With --spat it clips in the source CRS, then reprojects
- Careful: --a-srs only relabels, coordinates stay the same
- A CSV stores no CRS: the 4326 shown is not written in the file
- Declare the source with --s-srs and the data lands in the right place

## Data and credits

La Candelaria, Bogotá. Streets and places (schools, parks, museums and universities), from the open map services of Catastro Bogotá (queried 18 Dec 2026). Catastro Bogotá (UAECD) data: CC BY 4.0 (<https://creativecommons.org/licenses/by/4.0/>), processed for this series.

Streets (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/9><br>
Schools (Education Secretariat): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/educacion/infraestructuraeducativa/MapServer/0><br>
Universities (Education Secretariat): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/educacion/infraestructuraeducativa/MapServer/1><br>
Museums (Culture Secretariat): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/recreaciondeporte/equipamiento/MapServer/6><br>
Parks (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/17>

Thanks to UAECD (Bogotá Cadastre), the Education Secretariat (SED) and the Culture, Recreation and Sport Secretariat (SCRD) for making these data open.

Made by Jose Gregorio Rincon, GIS Developer.<br>
LinkedIn: <https://www.linkedin.com/in/jgregoriorincon><br>
GitHub: <https://github.com/jgregoriorincon>
{ .made-by }
