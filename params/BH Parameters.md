## BH.lum

Multi-line description, must keep indentation.

**Type:** Double

**Unit:** ergs/s

**Values:** Condition e.g. greater than 0 or list e.g. \[1, 2, 5\]

**Parent(s):**

-   `bh.rad_type_to_make_wind`{.interpreted-text role="ref"}: `brems`,
    `cloudy`, `model`, `power`

**File:** [setup_star_bh.c](https://github.com/agnwinds/python/blob/master/source/setup_star_bh.c)

## BH.rad\_type\_to\_make\_wind

Multi-line description, must keep indentation.

**Type:** Enumerator

**Values:**
<dl>
  <dt>bb</dt>
  <dd>Multi-line description, must keep indentation.</dd>

  <dt>brems</dt>
  <dd>Multi-line description, must keep indentation.</dd>

  <dt>cloudy</dt>
  <dd>Multi-line description, must keep indentation.</dd>

  <dt>models</dt>
  <dd>Multi-line description, must keep indentation.</dd>

  <dt>power</dt>
  <dd>Multi-line description, must keep indentation.</dd>
</dl>

**File:** [setup_star_bh.c](https://github.com/agnwinds/python/blob/master/source/setup_star_bh.c)

## BH.power\_law\_index

Multi-line description, must keep indentation.

**Type:** Double

**Values:** Greater than 0

**Parent(s):**

-   `BH.rad_type_to_make_wind`{.interpreted-text role="ref"}: `cloudy`,
    `power`

**File:** [setup_star_bh.c](https://github.com/agnwinds/python/blob/master/source/setup_star_bh.c)

## BH.blackbody\_temp

Multi-line description, must keep indentation.

**Type:** Double

**Unit:** Kelvin

**Values:** Greater than 0

**Parent(s):**

-   `BH.rad_type_to_make_wind`{.interpreted-text role="ref"}: bb

**File:** [setup_star_bh.c](https://github.com/agnwinds/python/blob/master/source/setup_star_bh.c)

## BH.power\_law\_cutoff

Adds a low-frequency cutoff to the power law spectrum.

**Type:** Double

**Unit:** ??? Hz ???

**Values:** Greater than or equal to 0

**Parent(s):**

-   `BH.rad_type_to_make_wind`{.interpreted-text role="ref"}: power

**File:** [setup_star_bh.c](https://github.com/agnwinds/python/blob/master/source/setup_star_bh.c)

## BH.rad\_type\_in\_final\_spectrum

Multi-line description, must keep indentation.

**Type:** Enumerator

**Values:**

brems

:   Multi-line description, must keep indentation.

cloudy

:   Multi-line description, must keep indentation.

power

:   Multi-line description, must keep indentation.

**Parent(s):**

-   `Spectrum_cycles`{.interpreted-text role="ref"}: Greater than or
    equal to 0

**File:** python.c

## BH.radiation


Whether or not the BH/AGN should radiate.

**Type:** Boolean (yes/no)

**Parent(s):**

-   `System_type`{.interpreted-text role="ref"}: agn

**File:** [setup_star_bh.c](https://github.com/agnwinds/python/blob/master/source/setup_star_bh.c)

## BH.geometry\_for\_pl\_source

Multi-line description, must keep indentation.

**Type:** Enumerator

**Values:**

lamp\_post

:   Multi-line description, must keep indentation.

sphere

:   Multi-line description, must keep indentation.

**Parent(s):**

-   `bh.radiation`{.interpreted-text role="ref"}: `True`

**File:** [setup_star_bh.c](https://github.com/agnwinds/python/blob/master/source/setup_star_bh.c)
