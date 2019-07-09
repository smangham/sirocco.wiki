---
subtitle: 'Wind\_heating.extra\_processes'
title: 'Wind\_heating'
---

Multi-line description, must keep indentation.

**Type:** Enumerator

**Values:**

adiabatic

:   Multi-line description, must keep indentation.

both

:   Multi-line description, must keep indentation.

none

:   Multi-line description, must keep indentation.

nonthermal

:   Multi-line description, must keep indentation.

**File:** setup.c

Wind\_heating.kpacket\_frac
===========================

Multi-line description, must keep indentation.

**Type:** Double

**Unit:** None

**Values:** Condition e.g. greater than 0 or list e.g. \[1, 2, 5\]

**Parent(s):**

-   `Wind_heating.extra_processes`{.interpreted-text role="ref"}:
    `nonthermal`, `both`
-   `Line_transfer`{.interpreted-text role="ref"}: `macro_atoms`,
    `macro_atoms_thermal_trapping`

**File:** setup.c

Wind\_heating.extra\_luminosity
===============================

This is a very special option put in place for modelling FU Ori stars,
and should be used with extreme caution. Determines the shock factor.

**Type:** Double

**Values:** Condition e.g. greater than 0 or list e.g. \[1, 2, 5\]

**Parent(s):**

-   `Wind_heating.extra_processes`{.interpreted-text role="ref"}:
    `nonthermal`, `both`

**File:** setup.c
