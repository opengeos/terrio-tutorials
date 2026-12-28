---
description: "Simplify geometries with fewer vertices, or densify them, and compare the results. You will try several tolerances on the streets and see how much detail you can drop before the shape changes."
image: https://i.ytimg.com/vi/0h61dnxOEWI/maxresdefault.jpg
---

# Simplify and densify geometries

<div class="video-embed">
  <iframe src="https://www.youtube-nocookie.com/embed/0h61dnxOEWI" title="Simplify and densify geometries with terrio" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

[Module 3: Vector data](index.md) · Lesson 3.12 · 0:51 · 2026-12-23 · [Watch on YouTube](https://youtu.be/0h61dnxOEWI)

Simplify geometries with fewer vertices, or densify them, and compare the results. You will try several tolerances on the streets and see how much detail you can drop before the shape changes.

## In this video

- simplify at 10 metres leaves 222, barely noticeable
- At 50 metres 101 remain and the shape changes
- At 200 the shape is lost
- douglas-peucker is another method with another result
- vertices shows the points of each line
- segmentize adds vertices: no segment exceeds 20 m
- At 5 metres there are over 12,000
- simplify drops the ones that add nothing, and the shape stays

## Data and credits

La Candelaria, Bogotá. Streets and cadastral sectors, from the open map services of Catastro Bogotá (queried 18 Dec 2026). Catastro Bogotá (UAECD) data: CC BY 4.0 (<https://creativecommons.org/licenses/by/4.0/>), processed for this series.

Streets (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/9><br>
Cadastral sectors (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/3>

Thanks to UAECD (Bogotá Cadastre) for making these data open.

Made by Jose Gregorio Rincon, GIS Developer.<br>
LinkedIn: <https://www.linkedin.com/in/jgregoriorincon><br>
GitHub: <https://github.com/jgregoriorincon>
{ .made-by }
