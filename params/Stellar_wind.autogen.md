---
title: 'Stellar\_wind'
---

Stellar\_wind.mdot
==================

Mass loss rate for a wind modelled in terms of the Caster and Lamemers
prescription for a stellar wind.

**Type:** Double

**Unit:** M☉/year

**Values:** Greater than 0

**Parent(s):**

-   `Wind.type`{.interpreted-text role="ref"}: star

**File:** stellar\_wind.c

Stellar\_wind.radmin
====================

Inner edge in cm for a stellar wind, normally the radius of the star.

**Type:** Double

**Unit:** cm

**Values:** Greater than or equal to
`Central_object.radius`{.interpreted-text role="ref"}

**Parent(s):**

-   `Wind.type`{.interpreted-text role="ref"}: star

**File:** stellar\_wind.c

Stellar\_wind.radmax
====================

Multi-line description, must keep indentation.

**Type:** Double

**Unit:** cm

**Values:** Greater than or equal to
`Stellar_wind.radmin`{.interpreted-text role="ref"}

**Parent(s):**

-   `Wind.type`{.interpreted-text role="ref"}: star

**File:** stellar\_wind.c

Stellar\_wind.acceleration\_exponent
====================================

Exponent beta for the Caster and Lamers description of a stellar wind
v(r)=v\_o + (v\_inf - v\_o) (1+R\_s/r)\*\*beta

**Type:** Double

**Values:** Greater than or equal to 0

**Parent(s):**

-   `Wind.type`{.interpreted-text role="ref"}: star

**File:** stellar\_wind.c

Stellar\_wind.v\_infinity
=========================

The velocity at large distance of a stellar wind described in terms of
the Casters and Larmers equation v(r)=v\_o + (v\_inf - v\_o)
(1+R\_s/r)\*\*beta

**Type:** Double

**Unit:** cm/s

**Values:** Greater than 0

**Parent(s):**

-   `Wind.type`{.interpreted-text role="ref"}: star

**File:** stellar\_wind.c

Stellar\_wind.vbase
===================

Multi-line description, must keep indentation.

**Type:** Double

**Unit:** cm/s

**Values:** Condition e.g. greater than 0 or list e.g. \[1, 2, 5\]

**Parent(s):**

-   `Wind.type`{.interpreted-text role="ref"}: star

**File:** stellar\_wind.c
