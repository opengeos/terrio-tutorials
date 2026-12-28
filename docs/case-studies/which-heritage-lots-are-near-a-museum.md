---
description: "Which heritage lots are within a short walk of a museum? Answer it with terrio, step by step, measuring the distance in a straight line. You will select museums and heritage lots, buffer and intersect them, count the results by neighbourhood and use, and export the list as CSV and GeoJSON."
image: https://i.ytimg.com/vi/vKiXOmoNFd8/maxresdefault.jpg
---

# Which heritage lots are near a museum?

<div class="video-embed">
  <iframe src="https://www.youtube-nocookie.com/embed/vKiXOmoNFd8" title="Which heritage lots are near a museum? Using terrio" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

[Module 8: Case studies](index.md) · Lesson 8.6 · 3:03 · 2026-12-25 · [Watch on YouTube](https://youtu.be/vKiXOmoNFd8)

Which heritage lots are within a short walk of a museum? Answer it with terrio, step by step, measuring the distance in a straight line. You will select museums and heritage lots, buffer and intersect them, count the results by neighbourhood and use, and export the list as CSV and GeoJSON.

## In this video

- The case: which heritage lots are a short walk from a museum?
- Distances call for metres, so we move the layers to EPSG:9377
- Which kinds of place does the layer hold?
- We keep only the museums
- These are their names
- In the lots, the bic field flags the heritage properties
- We set the heritage lots apart
- Around each museum, buffer draws one hundred metres
- Overlapping circles dissolve into a single area
- The crossing: only the heritage lots that fall inside that area
- How many are there?
- By neighbourhood, to see where they cluster
- And by use: what those lots are used for today
- What if we walk further? We repeat with two hundred metres
- The distance changes the answer, so state it next to the figure
- erase gives the ones left out, useful to plan new routes
- To hand over the list, a CSV file
- For a web map, GeoJSON in longitude and latitude
- Note: clip cuts lots that cross the edge, it does not keep them whole
- The question was answered with a chain of four steps

## Data and credits

La Candelaria, Bogotá. Lots and places (schools, parks, museums and universities), from the open map services of Catastro Bogotá (queried 18 Dec 2026). Lot use: UAECD official lot layer. Catastro Bogotá (UAECD) data: CC BY 4.0 (<https://creativecommons.org/licenses/by/4.0/>), processed for this series.

Lots (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/19><br>
Buildings, floors per lot (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/7><br>
Cadastral sectors (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/3><br>
Lot use, official layer (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/catastro/lote/MapServer><br>
Heritage lots (Culture Secretariat): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/recreaciondeporte/bienesinterescultural/MapServer/1><br>
Schools (Education Secretariat): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/educacion/infraestructuraeducativa/MapServer/0><br>
Universities (Education Secretariat): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/educacion/infraestructuraeducativa/MapServer/1><br>
Museums (Culture Secretariat): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/recreaciondeporte/equipamiento/MapServer/6><br>
Parks (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/17>

Thanks to UAECD (Bogotá Cadastre), the Culture, Recreation and Sport Secretariat (SCRD) and the Education Secretariat (SED) for making these data open.

Made by Jose Gregorio Rincon, GIS Developer.<br>
LinkedIn: <https://www.linkedin.com/in/jgregoriorincon><br>
GitHub: <https://github.com/jgregoriorincon>
{ .made-by }
