# Hydro.thetamax
The maximum theta value to be read in from a hydrodynamic snapshot.
This is typically used to excise a dense disk from the midplane of
such a snapshot. Use a negative value to tell the code to use all
the data.

##### Type
 Double

##### Unit
 Degrees

##### Values

<dl>
    <dt>-1</dt>
    <dd>use all data</dd>
    <dt>X</dt>
    <dd>use up to that angle (typically less than 90)</dd>
</dl>

##### Parent(s)

* [[Wind.type|Wind Parameters#windtype]]: ``hydro``
**File:** [hydro_import.c](https://github.com/agnwinds/python/blob/master/source/hydro_import.c)


# Hydro.file
Relative path to a hydrodynamic snapshot file to be imported.

##### Type
 String

##### Parent(s)

* [[Wind.type|Wind Parameters#windtype]]: ``hydro``
**File:** [hydro_import.c](https://github.com/agnwinds/python/blob/master/source/hydro_import.c)


