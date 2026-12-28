---
description: "Clean and analyse a lidar point cloud: remove noise, build the ground surface and measure heights above it. You will filter the point classes, compute height above ground and keep what rises above ten metres."
image: https://i.ytimg.com/vi/EtyvYY3mnlQ/maxresdefault.jpg
---

# Clean a lidar point cloud

<div class="video-embed">
  <iframe src="https://www.youtube-nocookie.com/embed/EtyvYY3mnlQ" title="Clean a lidar point cloud with terrio" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

[Module 6: Other formats](index.md) · Lesson 6.2 · 0:52 · 2026-12-23 · [Watch on YouTube](https://youtu.be/EtyvYY3mnlQ)

Clean and analyse a lidar point cloud: remove noise, build the ground surface and measure heights above it. You will filter the point classes, compute height above ground and keep what rises above ten metres.

## In this video

- Each point has a class, and there is a lot of noise
- With the noise, the surface is useless
- filter range removes the noise classes
- Ground points alone give the bare terrain
- hag\_nn computes the height above ground
- count shows how many points fall in each cell
- expression keeps only what is above ten metres
- The result is clean COPC, with a VPC index

## Data and credits

lidar from USGS 3DEP, WI\_8County\_Columbia\_2020 (public domain), cropped and subsampled.

Lidar (USGS 3DEP, public bucket): s3://usgs-lidar-public/WI\_8County\_Columbia\_2020/

Thanks to the USGS for making these data open.

Made by Jose Gregorio Rincon, GIS Developer.<br>
LinkedIn: <https://www.linkedin.com/in/jgregoriorincon><br>
GitHub: <https://github.com/jgregoriorincon>
{ .made-by }
