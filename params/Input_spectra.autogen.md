---
subtitle: 'Input\_spectra.model\_file'
title: 'Input\_spectra'
---

In addition to being able to generate several types of spectra, such as
blackbodies and power laws, Python can read in a series of spectra which
are tabulated and are describable in terms of (usually) temperature and
gravity). This parameter defines the name of the file which gives the
location of the individual spectra and the temperate and gravity
associated with each spectrum. (One may wish to use the same files for
several radiation sources, viz the disk and the star) Python actually
only reads in the data the first time.

**Type:** String

**Parent(s):**

-   `Central_object.rad_type_to_make_wind`{.interpreted-text
    role="ref"}: models
-   `Central_object.rad_type_in_final_spectrum`{.interpreted-text
    role="ref"}: models
-   `Disk.rad_type_to_make_wind`{.interpreted-text role="ref"}: models
-   `Disk.rad_type_in_final_spectrum`{.interpreted-text role="ref"}:
    models
-   `Boundary_layer.rad_type_to_make_wind`{.interpreted-text
    role="ref"}: models
-   `Boundary_layer.rad_type_in_final_spectrum`{.interpreted-text
    role="ref"}: models
-   `BH.rad_type_to_make_wind`{.interpreted-text role="ref"}: models
-   `BH.rad_type_in_final_spectrum`{.interpreted-text role="ref"}:
    models

**File:** setup.c
