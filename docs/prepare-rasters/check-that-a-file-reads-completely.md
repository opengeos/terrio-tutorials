---
description: "Make sure a file can be read completely, not just its header, with check. You will catch a truncated file that the header alone would not reveal."
image: https://i.ytimg.com/vi/vsaLArZ6fs8/maxresdefault.jpg
---

# Check that a file reads completely

<div class="video-embed">
  <iframe src="https://www.youtube-nocookie.com/embed/vsaLArZ6fs8" title="Check that a file reads completely with terrio" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

[Module 4: Prepare rasters](index.md) · Lesson 4.2 · 0:50 · 2026-12-23 · [Watch on YouTube](https://youtu.be/vsaLArZ6fs8)

Make sure a file can be read completely, not just its header, with check. You will catch a truncated file that the header alone would not reveal.

## In this video

- On vectors it counts the features
- With --json the counts are ready for a script
- Let us try with a copy cut in half
- info does not notice: what it shows here is the header
- check does fail, and returns status 1
- On a large COG it reads the base resolution
- With --overviews and --masks it also reads pyramids and masks
- Readable does not mean identical to the original: keep that in mind

## Data and credits

La Candelaria, Bogotá. Streets and terrain, from the open map services of Catastro Bogotá (queried 18 Dec 2026). The terrain is not a survey: it was interpolated for this series from UAECD contour lines. Catastro Bogotá (UAECD) data: CC BY 4.0 (<https://creativecommons.org/licenses/by/4.0/>), processed for this series.

Streets (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/9><br>
Contour lines, source of the terrain (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/16>

Thanks to UAECD (Bogotá Cadastre) for making these data open.

Made by Jose Gregorio Rincon, GIS Developer.<br>
LinkedIn: <https://www.linkedin.com/in/jgregoriorincon><br>
GitHub: <https://github.com/jgregoriorincon>
{ .made-by }
