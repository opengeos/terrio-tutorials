---
description: "Four loose layers must reach another team that can understand them without asking: turn them into one validated delivery with terrio. You will reproject them to metres, gather them in a GeoPackage, repair geometries, add CSV and GeoJSON copies and pack everything in a zip that reads without unzipping."
image: https://i.ytimg.com/vi/IK0OrGJruLQ/maxresdefault.jpg
---

# Prepare a data handover: a case study

<div class="video-embed">
  <iframe src="https://www.youtube-nocookie.com/embed/IK0OrGJruLQ" title="Prepare a data handover with terrio: a case study" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

[Module 8: Case studies](index.md) · Lesson 8.2 · 3:37 · 2026-12-25 · [Watch on YouTube](https://youtu.be/IK0OrGJruLQ)

Four loose layers must reach another team that can understand them without asking: turn them into one validated delivery with terrio. You will reproject them to metres, gather them in a GeoPackage, repair geometries, add CSV and GeoJSON copies and pack everything in a zip that reads without unzipping.

## In this video

- The case: four loose layers that another team must receive and understand
- The agreement: a single GeoPackage, in metres, in the national system
- Before transforming, confirm the source system
- convert creates the GeoPackage and reprojects the lots in one go
- The other layers go into the same file with append
- One file, four layers
- Every layer is now in metres: we look at one to confirm
- Invalid geometries are repaired before handing over
- We repair the lots and build the final version
- The other layers are appended just as before
- gpkg-validate checks that the file follows the standard
- gpkg-tables shows what is inside, with no other tool
- The GeoPackage itself records how many features each layer has
- Spreadsheet users also get the places as a CSV file
- And for web publishing, the neighbourhoods as GeoJSON
- Gather everything in one folder
- Pack it into a zip that can be read without unzipping
- Check the zip from the inside
- Final test: read a layer straight from the package
- Delivered: one GeoPackage in one system, valid geometries, verified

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
