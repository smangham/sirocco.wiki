---
title: 'Boundary\_layer'
---

Boundary\_layer.radiation
=========================

Says whether the boundary layer will radiate.

**Type:** Boolean (yes/no)

**Parent(s):**

-   `System_type`{.interpreted-text role="ref"}: `star`, `binary`

**File:** setup\_star\_bh.c

Boundary\_layer.luminosity
--------------------------

The luminosity of the boundary layer

**Type:** Double

**Unit:** ergs/s

**Values:** Greater than 0

**Parent(s):**

-   `Boundary_layer.radiation`{.interpreted-text role="ref"}: `True`
-   `Boundary_layer.rad_type_to_make_wind`{.interpreted-text
    role="ref"}: power

**File:** setup\_star\_bh.c

Boundary\_layer.temp
--------------------

The temperature of the boundary layer in situations where temperature is
meaningful in generating the spectrum

**Type:** Double

**Unit:** Kelvin

**Values:** Greater than 0

**Parent(s):**

-   `Boundary_layer.radiation`{.interpreted-text role="ref"}: `True`
-   `Boundary_layer.rad_type_to_make_wind`{.interpreted-text
    role="ref"}: power

**File:** setup.c

Boundary\_layer.rad\_type\_to\_make\_wind
=========================================

Multi-line description, must keep indentation.

**Type:** Enumerator

**Values:**

bb

:   Multi-line description, must keep indentation.

models

:   Multi-line description, must keep indentation.

power

:   Multi-line description, must keep indentation.

**File:** setup\_star\_bh.c

Boundary\_layer.rad\_type\_in\_final\_spectrum
==============================================

Multi-line description, must keep indentation.

**Type:** Enumerator

**Values:**

bb

:   Multi-line description, must keep indentation.

models

:   Multi-line description, must keep indentation.

uniform

:   Multi-line description, must keep indentation.

**Parent(s):**

-   `Spectrum_cycles`{.interpreted-text role="ref"}: Greater than or
    equal to 0

**File:** python.c
