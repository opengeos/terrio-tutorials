---
description: "Check polygon coverages for gaps and overlaps, repair them and simplify shared edges without pulling neighbours apart. You will see why simplifying polygons one by one breaks a coverage, and how to do it safely."
image: https://i.ytimg.com/vi/7iqw4A_N6VU/maxresdefault.jpg
---

# Check and repair polygon coverages

<div class="video-embed">
  <iframe src="https://www.youtube-nocookie.com/embed/7iqw4A_N6VU" title="Check and repair polygon coverages with terrio" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

[Module 3: Vector data](index.md) · Lesson 3.6 · 0:49 · 2026-12-23 · [Watch on YouTube](https://youtu.be/7iqw4A_N6VU)

Check polygon coverages for gaps and overlaps, repair them and simplify shared edges without pulling neighbours apart. You will see why simplifying polygons one by one breaks a coverage, and how to do it safely.

## In this video

- check-coverage finds no errors in the original
- Simplifying each one on its own pulls them apart
- Now gaps and overlaps show up in red
- clean-coverage repairs them
- Six flags remain: worth checking by eye
- simplify-coverage keeps the shared edges
- And its result passes the check
- And preserve-boundary simplifies without moving the outer outline

## Data and credits

La Candelaria, Bogotá. Cadastral sectors, from the open map services of Catastro Bogotá (queried 18 Dec 2026). Catastro Bogotá (UAECD) data: CC BY 4.0 (<https://creativecommons.org/licenses/by/4.0/>), processed for this series.

Cadastral sectors (UAECD): <https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services/Mapa_Referencia/mapa_base_3857/MapServer/3>

Thanks to UAECD (Bogotá Cadastre) for making these data open.

Made by Jose Gregorio Rincon, GIS Developer.<br>
LinkedIn: <https://www.linkedin.com/in/jgregoriorincon><br>
GitHub: <https://github.com/jgregoriorincon>
{ .made-by }
