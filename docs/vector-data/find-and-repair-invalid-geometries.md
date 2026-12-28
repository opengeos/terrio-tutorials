---
description: "Find invalid geometries and repair them before they break your analysis. The broken shapes in the example were made for this video. You will spot each broken shape, repair it and then dissolve the lots by neighbourhood."
image: https://i.ytimg.com/vi/19xbiAWns4U/maxresdefault.jpg
---

# Find and repair invalid geometries

<div class="video-embed">
  <iframe src="https://www.youtube-nocookie.com/embed/19xbiAWns4U" title="Find and repair invalid geometries with terrio" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

[Module 3: Vector data](index.md) · Lesson 3.5 · 0:49 · 2026-12-23 · [Watch on YouTube](https://youtu.be/19xbiAWns4U)

Find invalid geometries and repair them before they break your analysis. The broken shapes in the example were made for this video. You will spot each broken shape, repair it and then dissolve the lots by neighbourhood.

## In this video

- is-valid tells which one fails and why
- make-valid repairs them
- Now all four are valid
- Some become multipolygons
- clean snaps vertices to a grid: careful, it distorts
- Two of the real lots cross themselves
- They are repaired without losing any
- Once repaired, the lots dissolve by neighbourhood

## Data and credits

La Candelaria, Bogotá. Lots, from the open map services of Catastro Bogotá (queried 18 Dec 2026). Lot use: UAECD official lot layer. Catastro Bogotá (UAECD) data: CC BY 4.0 (<https://creativecommons.org/licenses/by/4.0/>), processed for this series.

Lots (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/19><br>
Buildings, floors per lot (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/7><br>
Cadastral sectors (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/3><br>
Lot use, official layer (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/catastro/lote/MapServer><br>
Heritage lots (Culture Secretariat): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/recreaciondeporte/bienesinterescultural/MapServer/1>

Thanks to UAECD (Bogotá Cadastre) and the Culture, Recreation and Sport Secretariat (SCRD) for making these data open.

Made by Jose Gregorio Rincon, GIS Developer.<br>
LinkedIn: <https://www.linkedin.com/in/jgregoriorincon><br>
GitHub: <https://github.com/jgregoriorincon>
{ .made-by }
