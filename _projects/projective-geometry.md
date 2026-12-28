---
title: Camera Calibration and Plane Localization with Projective Geometry
short_title: Projective Geometry
subtitle: From pairs of symmetric points in two photos to a rectified ground plane, the camera's calibration matrix and its 3D pose.
degree: msc
order: 4
kind: Course project · Image Analysis and Computer Vision
role: Author
period: 2026
place: Politecnico di Milano
cover: /assets/images/projects/projective-geometry/reprojection.webp
cover_fit: cover
summary: Estimates the calibration matrix of an uncalibrated pinhole camera and its 3D pose with respect to a ground plane from pairs of symmetric points in two images, using vanishing points, homographies and least squares, with the pairs found automatically by SIFT and RANSAC.
tags: [MATLAB, Projective geometry, Camera calibration, SIFT, RANSAC, Computer Vision Toolbox]
links:
  - label: Repository
    url: https://github.com/riccardoserraino/Projective_Geometry
    icon: github
metrics:
  - value: "2"
    label: photos from one uncalibrated camera
  - value: "5"
    label: steps, each building on the last
  - value: Manual + auto
    label: hand-picked pairs or SIFT + RANSAC
pipeline:
  - title: Vanishing line
    text: Segments joining symmetric pairs meet at vanishing points that give the ground plane's vanishing line.
  - title: Symmetry axes
    text: The image of each drawing's symmetry axis, from the midpoints of the pairs.
  - title: Rectify
    text: Affine then metric rectification, to measure the true angle between the axes.
  - title: Calibrate
    text: Calibration matrix K of the camera from both images.
  - title: Localize
    text: Pose of the ground plane with respect to the camera, plotted in 3D.
---

## The problem

Two symmetric drawings lie on the floor, but their symmetry axes and outer borders are not visible. The scene is photographed twice by the same **uncalibrated** camera. The only usable features are **pairs of symmetric points**. From them alone, the pipeline recovers the geometry of the floor and the camera.

{% include figure.html src="/assets/images/projects/projective-geometry/symmetry-axes.webp" caption="Symmetric pairs, their midpoints and the fitted symmetry axes in the first image." narrow=true %}

## From the image to the plane

Lines through symmetric pairs are parallel on the floor, so in the image they meet at **vanishing points**; two of them give the **vanishing line** of the ground plane. With it, and with the right angles between each axis and its pairs, the plane is first **affinely** and then **metrically rectified**, so true angles and distances can be measured.

{% include figure-pair.html a="/assets/images/projects/projective-geometry/metric-rectification.webp" a_caption="Metric rectification of the ground plane" b="/assets/images/projects/projective-geometry/camera-3d.webp" b_caption="Recovered camera pose above the plane" %}

## Calibration and pose

Using both images, the pipeline estimates the camera's **calibration matrix K** (natural camera: zero skew, unit aspect ratio), then the **rotation and translation** of the ground plane with respect to the camera. Reprojecting a grid on the plane with K, R and t checks the result.

## Automatic pairs

Besides clicking the pairs by hand, an automatic version mirrors the image, matches **SIFT** features between the drawing and its mirror, and keeps the consistent pairs with **RANSAC**.

{% include figure.html src="/assets/images/projects/projective-geometry/sift-matches.webp" caption="Automatic symmetric pairs: SIFT matches between the image and its mirror." %}
