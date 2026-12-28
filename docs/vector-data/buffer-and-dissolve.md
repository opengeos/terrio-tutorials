---
description: "Build buffers around lines, points and polygons, and dissolve overlapping shapes. You will draw distance bands around streets and points, and merge what overlaps by neighbourhood."
image: https://i.ytimg.com/vi/UsDyuaCRXSg/maxresdefault.jpg
---

# Buffer and dissolve

<div class="video-embed">
  <iframe src="https://www.youtube-nocookie.com/embed/UsDyuaCRXSg" title="Buffer and dissolve with terrio" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

[Module 3: Vector data](index.md) · Lesson 3.9 · 0:49 · 2026-12-23 · [Watch on YouTube](https://youtu.be/UsDyuaCRXSg)

Build buffers around lines, points and polygons, and dissolve overlapping shapes. You will draw distance bands around streets and points, and merge what overlaps by neighbourhood.

## In this video

- buffer builds a 5 metre band on each side
- At 20 metres the bands start to merge
- On points you get 100 metre circles
- quad-segs controls how round the circle is
- With a negative distance the polygon shrinks
- dissolve merges what overlaps
- With field it groups the repaired lots by neighbourhood
- The result: 14 areas, one per value of the field

## Data and credits

La Candelaria, Bogotá. Lots, streets, places (schools, parks, museums and universities) and cadastral sectors, from the open map services of Catastro Bogotá (queried 18 Dec 2026). Lot use: UAECD official lot layer. Catastro Bogotá (UAECD) data: CC BY 4.0 (<https://creativecommons.org/licenses/by/4.0/>), processed for this series.

Lots (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/19><br>
Buildings, floors per lot (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/7><br>
Cadastral sectors (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/3><br>
Lot use, official layer (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/catastro/lote/MapServer><br>
Heritage lots (Culture Secretariat): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/recreaciondeporte/bienesinterescultural/MapServer/1><br>
Streets (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/9><br>
Schools (Education Secretariat): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/educacion/infraestructuraeducativa/MapServer/0><br>
Universities (Education Secretariat): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/educacion/infraestructuraeducativa/MapServer/1><br>
Museums (Culture Secretariat): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/recreaciondeporte/equipamiento/MapServer/6><br>
Parks (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/17>

Thanks to UAECD (Bogotá Cadastre), the Culture, Recreation and Sport Secretariat (SCRD) and the Education Secretariat (SED) for making these data open.

Made by Jose Gregorio Rincon, GIS Developer.<br>
LinkedIn: <https://www.linkedin.com/in/jgregoriorincon><br>
GitHub: <https://github.com/jgregoriorincon>
{ .made-by }
