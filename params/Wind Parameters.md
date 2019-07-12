# Wind.old_windfile
The rootname of a previously saved model in a calculation one wishes to
continue (with the possiblity of making changes to some of the details of
the radiation sources, or to extract spectra from different inclinations)

##### Type
 String

##### Parent(s)

* [[System_type|System_type Parameters#system_type]]: ``previous``
**File:** [python.c](https://github.com/agnwinds/python/blob/master/source/python.c)


# Wind.ionization
Multi-line description, must keep indentation.

##### Type
 Enumerator

##### Values

<dl>
    <dt>LTE_te</dt>
    <dd>Multi-line description, must keep indentation.
</dd>
    <dt>LTE_tr</dt>
    <dd>Multi-line description, must keep indentation.
</dd>
    <dt>ML93</dt>
    <dd>Multi-line description, must keep indentation.
</dd>
    <dt>fixed</dt>
    <dd>Multi-line description, must keep indentation.
</dd>
    <dt>matrix_bb</dt>
    <dd>Multi-line description, must keep indentation.
</dd>
    <dt>matrix_pow</dt>
    <dd>Multi-line description, must keep indentation.
</dd>
    <dt>on.the.spot</dt>
    <dd>Multi-line description, must keep indentation.
</dd>
</dl>

**File:** [setup.c](https://github.com/agnwinds/python/blob/master/source/setup.c)


## Wind.fixed_concentrations_file
The filename for the fixed ion concentrations if you have
set Wind_ionization to 2 (fixed). This file has format
[atomic_number  ionizationstage   ion fraction].

##### Type
 String

##### Parent(s)

* [[Wind.ionization|Wind Parameters#windionization]]: ``fixed``
**File:** [setup.c](https://github.com/agnwinds/python/blob/master/source/setup.c)


# Wind.radiation
Whether or not the wind should radiate.

##### Type
 Boolean (yes/no)

**File:** [python.c](https://github.com/agnwinds/python/blob/master/source/python.c)


# Wind.number_of_components
While most simple description of a wind consist of a single region of space, Python can calculate
radiative transfer through more complicated structres, where one region of space is described with one
prescription and another region of space with a second prescription. For example, one might want to place
a disk atmoosphere between the disk and a wind.  This parameter describes the number of components (aka domains)
of the wind.

##### Type
 Integer

##### Values

Greater than 0

##### Parent(s)

* [[System_type|System_type Parameters#system_type]]: ``star``, ``binary``, ``agn``


**File:** [python.c](https://github.com/agnwinds/python/blob/master/source/python.c)


## Wind.t.init
Starting temperature of the wind.

##### Type
 Double

##### Unit
 Kelvin

##### Values

Greater than 0

##### Parent(s)

* [[Wind.number_of_components|Wind Parameters#windnumber_of_components]]: Greater than 0. Once per domain.


**File:** [setup_domains.c](https://github.com/agnwinds/python/blob/master/source/setup_domains.c)


## Wind.coord_system
The coordinate system used for a describing a component of the wind.

##### Type
 Enumerator

##### Values

<dl>
    <dt>spherical</dt>
    <dd>Spherical</dd>
    <dt>cylindrical</dt>
    <dd>Cylindrical</dd>
    <dt>polar</dt>
    <dd>Spherical polar</dd>
    <dt>cyl_var</dt>
    <dd>Cylindrical varying z</dd>
</dl>

##### Parent(s)

* [[Wind.number_of_components|Wind Parameters#windnumber_of_components]]: Greater than 0. Once per wind.


**File:** [setup_domains.c](https://github.com/agnwinds/python/blob/master/source/setup_domains.c)


## Wind.radmax
Multi-line description, must keep indentation.

##### Type
 Double

##### Unit
 cm

##### Values

Greater than [[Central_object.radius|Central_object Parameters#central_objectradius]] and any minimum wind radii in the system.

##### Parent(s)

* [[Wind.number_of_components|Wind Parameters#windnumber_of_components]]: Greater than 0. Once per domain.


**File:** [setup_domains.c](https://github.com/agnwinds/python/blob/master/source/setup_domains.c)


## Wind.filling_factor
The volume filling factor of the outflow. The implementation
of clumping (microclumping) is described in
Matthews et al. (2016), 2016MNRAS.458..293M. Asked once per domain.

##### Type
 Double

##### Values

0 < f <= 1, where 1 is a fully smooth wind.

##### Parent(s)

* [[Wind.number_of_components|Wind Parameters#windnumber_of_components]]: Greater than 0. Once per domain.


**File:** [setup_domains.c](https://github.com/agnwinds/python/blob/master/source/setup_domains.c)


## Wind.dim.in.z_or_theta.direction
Winds are calulated on spherical, cylindrical, or polar grids.
This input variable gives the size of the grid in the z or theta
direction.  Because some grid cells are used as a buffer, the
actual wind cells are contained in a slightly smaller grid than
the number given.

Note that in some situations there may be more than one wind
component, known technically as a domain.  In that case the user
will be queried for this value mulitple times, one for each domain

##### Type
 Integer

##### Values

Greater than 0

##### Parent(s)

* [[Wind.number_of_components|Wind Parameters#windnumber_of_components]]: Greater than 0. Once per wind.

* [[Wind.type|Wind Parameters#windtype]]: Not imported


**File:** [setup_domains.c](https://github.com/agnwinds/python/blob/master/source/setup_domains.c)


## Wind.type
Multi-line description, must keep indentation.

##### Type
 Enumerator

##### Values

<dl>
    <dt>SV</dt>
    <dd>Multi-line description, must keep indentation.
</dd>
    <dt>corona</dt>
    <dd>Multi-line description, must keep indentation.
</dd>
    <dt>homologous</dt>
    <dd>Multi-line description, must keep indentation.
</dd>
    <dt>hydro</dt>
    <dd>Multi-line description, must keep indentation.
</dd>
    <dt>imported</dt>
    <dd>Multi-line description, must keep indentation.
</dd>
    <dt>kwd</dt>
    <dd>Multi-line description, must keep indentation.
</dd>
    <dt>shell</dt>
    <dd>Multi-line description, must keep indentation.
</dd>
    <dt>star</dt>
    <dd>Multi-line description, must keep indentation.
</dd>
    <dt>yso</dt>
    <dd>Multi-line description, must keep indentation.
</dd>
</dl>

##### Parent(s)

* [[Wind.number_of_components|Wind Parameters#windnumber_of_components]]: Greater than 0. Once per domain.


**File:** [setup_domains.c](https://github.com/agnwinds/python/blob/master/source/setup_domains.c)


### Wind.mdot
Multi-line description, must keep indentation.

##### Type
 Double

##### Unit
 M☉/year

##### Values

Greater than 0

##### Parent(s)

* [[Wind.type|Wind Parameters#windtype]]: ``knigge``, ``SV``


**File:** [['knigge.c', 'sv.c']](https://github.com/agnwinds/python/blob/master/source/knigge.c), [['knigge.c', 'sv.c']](https://github.com/agnwinds/python/blob/master/source/sv.c)


### Wind.model2import
The name of a file to containing a generic model to read in to python from an ascii file.  (Note
that this is not the same as reading in a model generated by python, but is intended to allow
one to read in a generic model in a variety of formats with only a limited amount of information
required).

##### Type
 String

##### Parent(s)

* [[Wind.type|Wind Parameters#windtype]]: ``imported``
**File:** [import.c](https://github.com/agnwinds/python/blob/master/source/import.c)


## Wind.dim.in.x_or_r.direction
Winds are calulated on spherical, cylindrical, or polar grids.
This input variable gives the size of the grid in the x or r
direction.  Because some grid cells are used as a buffer, the
actual wind cells are contained in a slightly smaller grid than
the number given.

Note that in some situations there may be more than one wind
component, known technically as a domain.  In that case the user
will be queried for this value mulitple times, one for each domain

##### Type
 Integer

##### Values

Greater than or equal to 4, to allow for boundaries.

##### Parent(s)

* [[Wind.number_of_components|Wind Parameters#windnumber_of_components]]: Greater than or equal to 0. Once per wind.

* [[Wind.type|Wind Parameters#windtype]]: Not imported


**File:** [setup_domains.c](https://github.com/agnwinds/python/blob/master/source/setup_domains.c)


