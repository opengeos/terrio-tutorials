---
description: "Recover space in a GeoPackage after deleting data with gpkg-repack. You will delete a layer, see that the file does not shrink, and compact it in place."
image: https://i.ytimg.com/vi/voskqM66Tok/maxresdefault.jpg
---

# Repack a GeoPackage

<div class="video-embed">
  <iframe src="https://www.youtube-nocookie.com/embed/voskqM66Tok" title="Repack a GeoPackage with terrio" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

[Module 3: Vector data](index.md) · Lesson 3.17 · 0:50 · 2026-12-23 · [Watch on YouTube](https://youtu.be/voskqM66Tok)

Recover space in a GeoPackage after deleting data with gpkg-repack. You will delete a layer, see that the file does not shrink, and compact it in place.

## In this video

- gpkg-tables also lists the internal tables
- One of them records how many features there are
- We delete the lots with sqlite3: no smaller file
- gpkg-repack compacts it in place
- It is still a valid GeoPackage
- The layer stays, empty, with its fields
- With json you get the values as stored
- Compacted and valid; here is the statement behind each table

## Data and credits

La Candelaria, Bogotá. Lots and streets, from the open map services of Catastro Bogotá (queried 18 Dec 2026). Lot use: UAECD official lot layer. Catastro Bogotá (UAECD) data: CC BY 4.0 (<https://creativecommons.org/licenses/by/4.0/>), processed for this series.

Lots (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/19><br>
Buildings, floors per lot (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/7><br>
Cadastral sectors (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/3><br>
Lot use, official layer (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/catastro/lote/MapServer><br>
Heritage lots (Culture Secretariat): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/recreaciondeporte/bienesinterescultural/MapServer/1><br>
Streets (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/9>

Thanks to UAECD (Bogotá Cadastre) and the Culture, Recreation and Sport Secretariat (SCRD) for making these data open.

Made by Jose Gregorio Rincon, GIS Developer.<br>
LinkedIn: <https://www.linkedin.com/in/jgregoriorincon><br>
GitHub: <https://github.com/jgregoriorincon>
{ .made-by }
