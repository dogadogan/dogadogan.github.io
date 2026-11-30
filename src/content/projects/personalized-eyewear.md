---
title: Automatic Lens Placement for Personalized 3D Printed Eyewear
short: Personalized 3D Printed Eyewear
authors:
- Qian Liu
- Ziyang Chen
- Kenan Bektaş
- Mustafa Doga Dogan
- Kaan Akşit
venue: 2026 ACM Symposium on Computational Fabrication (SCF) Poster
venueShort: SCF '26 Poster
venueUrl: https://scf.acm.org/2026/
year: 2026
order: 3.6
tags:
- fabrication
- design-tools
image: /images/projects/eyewear-scf26.jpg
links:
- label: project page
  url: https://owenl-520.github.io/eyewear.html
- label: poster
  url: https://www.kaanaksit.com/assets/pdf/LiuEtAl_SCF2026_Poster_Automatic_lens_placement_for_personalized_3d_printed_eyewear.pdf
- label: doi
  url: https://doi.org/10.1145/3828643.3858257
---

The growing need for comfortable eyewear, from prescription frames to AI-enabled glasses, increases the demand for personalized eyewear fitting for different facial morphologies. However, customization is challenging because each custom design must coordinate lens alignment, nose-pad contact, and frame geometry. We propose a pipeline that automatically aligns the lenses with the pupils. Specifically, we reconstruct a 3D face model from smartphone camera images and extract facial landmarks. We use the pupil landmarks to compute the Interpupillary Distance (IPD) to determine the lens positions. Then we refine the frame mesh using lattice-based deformation. We validate our method by manufacturing a personalized 3D printed eyewear prototype for three test users. All three test users report a comfortable fit, neither too loose nor too tight.
