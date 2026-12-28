---
description: "A delivery of six files arrives: before calculating anything with them, check with terrio that they read in full, say what they are and make sense. You will check files, read their fields, coordinate systems and bands, look for empty, repeated and out-of-range values, and find and repair invalid geometries."
image: https://i.ytimg.com/vi/5ugXg5lNIA4/maxresdefault.jpg
---

# Can this data delivery be trusted? A terrio case study

<div class="video-embed">
  <iframe src="https://www.youtube-nocookie.com/embed/5ugXg5lNIA4" title="Can this data delivery be trusted? A terrio case study" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

[Module 8: Case studies](index.md) · Lesson 8.1 · 4:06 · 2026-12-25 · [Watch on YouTube](https://youtu.be/5ugXg5lNIA4)

A delivery of six files arrives: before calculating anything with them, check with terrio that they read in full, say what they are and make sense. You will check files, read their fields, coordinate systems and bands, look for empty, repeated and out-of-range values, and find and repair invalid geometries.

## In this video

- The case: a delivery of six files arrived. Can we work with it?
- First, make sure every file reads in full: check goes past the header
- This is what a failure looks like: we cut a copy in half to try it
- Second, what each layer holds: how many features, which type and fields
- Streets are lines, with name, type, class and length fields
- The points are places of interest, each with a type and an address
- And the neighbourhoods are the polygons we will group by
- For a raster, look at size, resolution, bands and coordinate system
- The terrain file arrives with no coordinate system: info shows none
- That is finding one: its numbers are degrees, so we assign the system
- The layers use WGS 84: it is worth confirming what the code means
- Third, check everything lands in the same place: layers over the image
- To query with SQL, we put the lots into a GeoPackage
- Fourth, the attributes: which uses appear, and how many lots of each?
- Look for empty values in the fields we will use
- Codes should be unique: the most repeated one appears just once
- And the ranges: impossible heights and areas stand out here
- Fifth, the geometry: is-valid flags every polygon with its problem
- Count the invalid ones and read the reason for each
- make-valid can repair them, without touching the original
- Yes, with notes: the terrain system, empty uses and two geometries
- Readable, described, in place, attributes reviewed and geometry checked

## Data and credits

La Candelaria, Bogotá. Lots, streets, places (schools, parks, museums and universities), cadastral sectors, terrain and the 2025 orthophoto, from the open map services of Catastro Bogotá (queried 18 Dec 2026). Lot use: UAECD official lot layer. The terrain is not a survey: it was interpolated for this series from UAECD contour lines. The orthophoto was downloaded from the open ImageServer and cropped. Catastro Bogotá (UAECD) data: CC BY 4.0 (<https://creativecommons.org/licenses/by/4.0/>), processed for this series.

Lots (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/19><br>
Buildings, floors per lot (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/7><br>
Cadastral sectors (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/3><br>
Lot use, official layer (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/catastro/lote/MapServer><br>
Heritage lots (Culture Secretariat): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/recreaciondeporte/bienesinterescultural/MapServer/1><br>
Streets (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/9><br>
Schools (Education Secretariat): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/educacion/infraestructuraeducativa/MapServer/0><br>
Universities (Education Secretariat): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/educacion/infraestructuraeducativa/MapServer/1><br>
Museums (Culture Secretariat): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/recreaciondeporte/equipamiento/MapServer/6><br>
Parks (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/17><br>
Contour lines, source of the terrain (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/16><br>
Orthophoto 2025 (Catastro Bogotá): <https://serviciosgis.catastrobogota.gov.co/image/rest/services/imagenesfunciones/orthourbana2025funcion/ImageServer>

Thanks to UAECD (Bogotá Cadastre), the Culture, Recreation and Sport Secretariat (SCRD) and the Education Secretariat (SED) for making these data open.

Made by Jose Gregorio Rincon, GIS Developer.<br>
LinkedIn: <https://www.linkedin.com/in/jgregoriorincon><br>
GitHub: <https://github.com/jgregoriorincon>
{ .made-by }
