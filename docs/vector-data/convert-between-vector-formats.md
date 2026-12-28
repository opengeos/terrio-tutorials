---
description: "Convert between GeoJSON, GeoPackage, FlatGeobuf, GeoParquet, Shapefile and CSV. You will move one layer between formats, compare their sizes and see what each one keeps or loses."
image: https://i.ytimg.com/vi/waEQxvHsxWg/maxresdefault.jpg
---

# Convert between vector formats

<div class="video-embed">
  <iframe src="https://www.youtube-nocookie.com/embed/waEQxvHsxWg" title="Convert between vector formats with terrio" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

[Module 3: Vector data](index.md) · Lesson 3.1 · 0:48 · 2026-12-23 · [Watch on YouTube](https://youtu.be/waEQxvHsxWg)

Convert between GeoJSON, GeoPackage, FlatGeobuf, GeoParquet, Shapefile and CSV. You will move one layer between formats, compare their sizes and see what each one keeps or loses.

## In this video

- convert picks the format from the output extension
- FlatGeobuf and GeoParquet work the same; here are the sizes
- A Shapefile is several files
- In CSV, AS\_XY writes X and Y columns, but the CRS is lost
- With --nln and --append one GeoPackage holds several layers
- And with -l you convert only the layer you want
- And with -f you pick the format: the same layer, wherever you need it

## Data and credits

La Candelaria, Bogotá. Lots, streets and places (schools, parks, museums and universities), from the open map services of Catastro Bogotá (queried 18 Dec 2026). Lot use: UAECD official lot layer. Catastro Bogotá (UAECD) data: CC BY 4.0 (<https://creativecommons.org/licenses/by/4.0/>), processed for this series.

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
