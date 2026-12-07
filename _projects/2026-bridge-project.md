---
layout: project
title: Truss Bridge Design Project
description: Truss Design Project
technologies:
  - None
featured: true   # change to true to always show this project on your home page
image: /assets/images/bridge-sketch.png
imagealt: Hand drawn sketch of truss bridge.
---


For a class, we were asked to design a truss bridge able to withstanda maximum, uniformly distributed pedestrian load equivalent to 30 kN with a munimum factor of safety of 2.0. The loading had to be trnsferred symmetrically to two longitudinal trusses. This design was required to be rigid, constructed from straight members connected by idealized pin joints, and symmetrical about the centerline. The bridge span had to be 12 m, the truss hight 2.0-3.0 m, and the bridge width 2.0 m. The maximum allowed vertical deflection was 25 mm. 

The trusses are made of square structural steel rods because it was the most cost effective at the lightest weight with the required strength. I used a Pratt Truss design.

![Final bridge design]({{ "/assets/images/final-bridge-design.png" | relative_url }}){: .inline-image-r style="width: 200px"}

A force analysis was conducted on the design using the method of joints. The cross sectional areas and side lengths were calculated separately for the top (side length 46.7 mm), bottom (8.28 mm), vertical (15.1 mm), and diagonal members (29.3 mm).

![Final bridge design]({{ "/assets/images/bridge-force-analysis.png" | relative_url }}){: .inline-image-r style="width: 200px"}

![Final bridge design]({{ "/assets/images/bridge-areas.png" | relative_url }}){: .inline-image-r style="width: 200px"}

I conducted the truss deflection analysis by finding the vertical deflection of the design using the unit-load method for truss deflection and comparing it to the max allowed deflection of 25 mm. This was calculated to be 4.481 mm.

![Final bridge design]({{ "/assets/images/bridge-deflection-analysis.png" | relative_url }}){: .inline-image-r style="width: 200px"}

AI disclosure: I used AI to check my calculations for the force analysis and the cross sectional area calculation. I sent a picture of my force calculations and my cross sectional area calculations to Claude and recieved a minor correction that I mixed up some of my forces in the symmetry section. Since I originally designed all the lengths to be the same, it suggested to make the trusses different lengths by group. I checked if this was standard by looking at the truss cross sectional areas of existing Pratt bridges. In particular, I took an example from COMSOL Multiphysics.