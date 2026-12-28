---
description: "Work with multidimensional netCDF and Zarr data: read windows, slice dimensions, convert and mosaic. You will read a small window of a large array, turn it into Zarr and bring the result back to GeoTIFF."
image: https://i.ytimg.com/vi/iuaP7CiNwU8/maxresdefault.jpg
---

# Multidimensional netCDF and Zarr arrays

<div class="video-embed">
  <iframe src="https://www.youtube-nocookie.com/embed/iuaP7CiNwU8" title="Multidimensional netCDF and Zarr arrays with terrio" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

[Module 6: Other formats](index.md) · Lesson 6.1 · 0:49 · 2026-12-23 · [Watch on YouTube](https://youtu.be/iuaP7CiNwU8)

Work with multidimensional netCDF and Zarr data: read windows, slice dimensions, convert and mosaic. You will read a small window of a large array, turn it into Zarr and bring the result back to GeoTIFF.

## In this video

- mdread reads just a window: 3 rows by 4 columns
- isel fixes a dimension and slice steps by ten
- transpose swaps the order of the dimensions
- The orthophoto becomes a three dimensional array
- Careful: mdread returns these bytes as signed
- mdconvert turns netCDF into Zarr
- mdmosaic joins two halves by their coordinates
- And translate brings the result back to GeoTIFF

## Data and credits

La Candelaria, Bogotá. Terrain and the 2025 orthophoto, from the open map services of Catastro Bogotá (queried 18 Dec 2026). The terrain is not a survey: it was interpolated for this series from UAECD contour lines. The orthophoto was downloaded from the open ImageServer and cropped. Catastro Bogotá (UAECD) data: CC BY 4.0 (<https://creativecommons.org/licenses/by/4.0/>), processed for this series.

Contour lines, source of the terrain (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/16><br>
Orthophoto 2025 (Catastro Bogotá): <https://serviciosgis.catastrobogota.gov.co/image/rest/services/imagenesfunciones/orthourbana2025funcion/ImageServer>

Thanks to UAECD (Bogotá Cadastre) for making these data open.

Made by Jose Gregorio Rincon, GIS Developer.<br>
LinkedIn: <https://www.linkedin.com/in/jgregoriorincon><br>
GitHub: <https://github.com/jgregoriorincon>
{ .made-by }
