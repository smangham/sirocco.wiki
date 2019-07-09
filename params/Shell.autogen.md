---
title: Shell
---

Shell.wind\_v\_at\_rmin
=======================

The velocity of a shell wind at the inner edge of the shell - the
variation of the velocity in the shell is set by the velocity law
exponent. It allows a gradient to be enforced.

**Type:** Double

**Unit:** cm/s

**Values:** Greater than or equal to 0

**Parent(s):**

-   `Wind.type`{.interpreted-text role="ref"}: shell

**File:** shell\_wind.c

Shell.wind.radmax
=================

Multi-line description, must keep indentation.

**Type:** Double

**Unit:** cm

**Values:** Greater than `Shell.wind.radmin`{.interpreted-text
role="ref"}

**Parent(s):**

-   `Wind.type`{.interpreted-text role="ref"}: shell

**File:** shell\_wind.c

Shell.wind\_mdot
================

The mass loss through a diagnostic shell type wind. One normally sets
this experimentally in order to get a required hydrogen density in the
shell

**Type:** Double

**Unit:** M☉/year

**Values:** Greater than 0

**Parent(s):**

-   `Wind.type`{.interpreted-text role="ref"}: shell

**File:** shell\_wind.c

Shell.wind.v\_at\_rmax
======================

The velocity of a shell wind at the outer edge of the shell - the
variation of the velocity in the shell is set by the velocity law
exponent. It allows a gradient to be enforced.

**Type:** Double

**Unit:** cm/s

**Values:** Greater than or equal to 0

**Parent(s):**

-   `Wind.type`{.interpreted-text role="ref"}: shell

**File:** shell\_wind.c

Shell.wind.radmin
=================

The innermost edge of a diagnostic type of wind made up of a single
(ideally thin) shell.

**Type:** Double

**Unit:** cm

**Values:** Greater than 0

**Parent(s):**

-   `Wind.type`{.interpreted-text role="ref"}: shell

**File:** shell\_wind.c

Shell.wind.acceleration\_exponent
=================================

Exponent beta for the Caster and Lamers description of a stellar wind
v(r)=v\_o + (v\_inf - v\_o) (1+R\_s/r)\*\*beta for a shell wind.

**Type:** Double

**Values:** Greater than or equal to 0

**Parent(s):**

-   `Wind.type`{.interpreted-text role="ref"}: shell

**File:** shell\_wind.c
