---
title: Towing Apps (GVWR & B&W Continuum)
description: Cross-platform Flutter towing tools for Hall Logic — GVWR safety ratings, and the B&W Continuum Setup Assistant with a Dart FFI bridge to MATLAB-generated native algorithms.
date: 2024-06-01
template: portfolio
technologies: ["Flutter", "Dart", "Android", "Apple", "C++"]
image: ./thumbnail.png
---

Cross-platform Flutter apps for Hall Logic, shipped on both [Google Play](https://play.google.com/store/apps/developer?id=Hall+Logic&hl=en-us) and the App Store.

[row]
[col]
![image](./gvwr_setup.webp)

### GVWR
[GVWR](https://play.google.com/store/apps/details?id=com.halllogic.android.towratings&hl=en_US) is a towing safety companion: enter truck and trailer ratings, cargo, and tongue weight, and the app calculates whether the setup stays within safe limits. Supports multiple saved setups and metric/imperial units.

![image](./gvwr_weights.webp)
[/col]
[col]
![image](./bw_hero.webp)

### B&W Continuum Setup Assistant
[B&W Trailer Hitches / Continuum](https://play.google.com/store/apps/details?id=com.halllogic.wdtool&hl=en_US) walks users through setting up a B&W Continuum weight-distribution hitch — measuring pitch with the phone, then guiding pump pressure to the optimum point.

The hitch algorithm is MATLAB / Simulink codegen compiled to native C, called from Flutter through a **Dart FFI bridge** (`DynamicLibrary` on iOS/Android) so the same validated signal-conditioning and pitch math runs on-device during the guided adjustment flow.

[/col]
[/row]

[row]
[col]
![image](./bw_start.png)
[/col]
[col]
![image](./bw_measurement.png)
[/col]
[col]
![image](./bw_pump.png)
[/col]
[/row]

Built with Flutter and Dart for iOS and Android, with native C generated from MATLAB for the Continuum measurement pipeline.
