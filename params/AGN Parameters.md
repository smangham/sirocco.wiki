## AGN.power_law_cutoff
An advanced option - this is a low frequency cutoff for an AGN power law
spectrum. It prevents the powerlaw being applied to low frequencies and
giving an odd SED.

**Type:** Double

**Unit:** Hz

**Values:** Greater than 0

**Parent(s):**

-   [[BH.radiation|BH Parameters#bhradiation]]: `True`

**File:** setup_star_bh.c

## AGN.power_law_index

The exponent alpha in a power law SED applied to an AGN central source
of the form
![L_\nu=K\nu^{\alpha}](https://latex.codecogs.com/gif.latex?L_{nu}=K\nu^\alpha)

**Type:** Double

**Values:** Any - but sign is not assumed, so for negative index use a
negative value

**Parent(s):**

-   [[BH.radiation|BH Parameters#bhradiation]]: `True`

**File:** [setup_star_bh.c](https://github.com/agnwinds/python/blob/master/source/setup_star_bh.c)

## AGN.bremsstrahlung\_alpha

The frequency exponent alpha in bremstrahlung SED of the form
![L_\nu=\nu^{\alpha}e^{-h\nu/KT}](https://latex.codecogs.com/gif.latex?L_\nu=\nu^{\alpha}e^{-h\nu/KT})

**Type:** Double

**Values:** Any - sign is not assumed so use negative if you want
negative

**Parent(s):**

-   `BH.rad_type_to_make_wind`{.interpreted-text role="ref"}: brems

**File:** [setup_star_bh.c](https://github.com/agnwinds/python/blob/master/source/setup_star_bh.c)

## AGN.bremsstrahlung\_temp

The temperature T in bremstrahlung SED of the form L\_nu=nu\*\*alpha
exp(-hnu/kT)

**Type:** Double

**Unit:** K

**Values:** Greater than 0

**Parent(s):**

-   `BH.rad_type_to_make_wind`{.interpreted-text role="ref"}: brems

**File:** [setup_star_bh.c](https://github.com/agnwinds/python/blob/master/source/setup_star_bh.c)


## AGN.lamp\_post\_height

Generates the AGN/BH source from two points, located symmetrically above
the axes of the central object.

**Type:** Double

**Unit:** `Central_object.radius`{.interpreted-text role="ref"}

**Values:** Greater than 0

**Parent(s):**

-   [BH.geometry_for_pl_source](): `lamp_post`

  **File:** [setup_star_bh.c](https://github.com/agnwinds/python/blob/master/source/setup_star_bh.c)
