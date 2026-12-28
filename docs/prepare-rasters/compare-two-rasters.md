---
description: "Compare two rasters and understand every difference in type, pixels and metadata. You will tell apart differences in type, pixels and metadata, and use the exit status in a script."
image: https://i.ytimg.com/vi/0y104egdwAs/maxresdefault.jpg
---

# Compare two rasters

<div class="video-embed">
  <iframe src="https://www.youtube-nocookie.com/embed/0y104egdwAs" title="Compare two rasters with terrio" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

[Module 4: Prepare rasters](index.md) · Lesson 4.3 · 0:49 · 2026-12-23 · [Watch on YouTube](https://youtu.be/0y104egdwAs)

Compare two rasters and understand every difference in type, pixels and metadata. You will tell apart differences in type, pixels and metadata, and use the exit status in a script.

## In this video

- Compressing changes the file size, and it says so
- With --skip-binary bytes are not compared: the data match
- Now a copy stored as integers
- Three differences: type, pixels and maximum; status is 3
- With --json each difference comes classified
- And per band: differing pixels and largest difference
- With --skip-all-optional only the basic comparisons remain
- Status 1 can also mean an error: read the message

## Data and credits

La Candelaria, Bogotá. Terrain, from the open map services of Catastro Bogotá (queried 18 Dec 2026). The terrain is not a survey: it was interpolated for this series from UAECD contour lines. Catastro Bogotá (UAECD) data: CC BY 4.0 (<https://creativecommons.org/licenses/by/4.0/>), processed for this series.

Contour lines, source of the terrain (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/16>

Thanks to UAECD (Bogotá Cadastre) for making these data open.

Made by Jose Gregorio Rincon, GIS Developer.<br>
LinkedIn: <https://www.linkedin.com/in/jgregoriorincon><br>
GitHub: <https://github.com/jgregoriorincon>
{ .made-by }
