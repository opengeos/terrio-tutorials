---
description: "Turn a table with coordinates into a point layer with make-point, assign its CRS and load it into a GeoPackage. You will build the geometry from X, Y and Z columns, assign its coordinate system and add rows to the layer."
image: https://i.ytimg.com/vi/BgFZlIaZApM/maxresdefault.jpg
---

# Turn a table with coordinates into points

<div class="video-embed">
  <iframe src="https://www.youtube-nocookie.com/embed/BgFZlIaZApM" title="Turn a table with coordinates into points with terrio" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

[Module 3: Vector data](index.md) · Lesson 3.2 · 0:49 · 2026-12-23 · [Watch on YouTube](https://youtu.be/BgFZlIaZApM)

Turn a table with coordinates into a point layer with make-point, assign its CRS and load it into a GeoPackage. You will build the geometry from X, Y and Z columns, assign its coordinate system and add rows to the layer.

## In this video

- info shows its fields
- make-point builds the geometry from X and Y
- The CRS is assigned with dst-crs
- With z the elevation is stored in the geometry too
- nln names the layer
- To get metres, convert reprojects
- With sql you filter the museums
- With append you add rows to the layer; here they double

## Data and credits

La Candelaria, Bogotá. Places (schools, parks, museums and universities) and cadastral sectors, from the open map services of Catastro Bogotá (queried 18 Dec 2026). Catastro Bogotá (UAECD) data: CC BY 4.0 (<https://creativecommons.org/licenses/by/4.0/>), processed for this series.

Schools (Education Secretariat): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/educacion/infraestructuraeducativa/MapServer/0><br>
Universities (Education Secretariat): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/educacion/infraestructuraeducativa/MapServer/1><br>
Museums (Culture Secretariat): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/recreaciondeporte/equipamiento/MapServer/6><br>
Parks (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/17><br>
Cadastral sectors (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/3>

Thanks to UAECD (Bogotá Cadastre), the Education Secretariat (SED) and the Culture, Recreation and Sport Secretariat (SCRD) for making these data open.

Made by Jose Gregorio Rincon, GIS Developer.<br>
LinkedIn: <https://www.linkedin.com/in/jgregoriorincon><br>
GitHub: <https://github.com/jgregoriorincon>
{ .made-by }
