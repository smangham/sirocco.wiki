# Disk.radmax
The outer edge of the disk.  Photons inside this radius are
absorbed or re-radiated.  Photons which are outside this radius
pass through the disk plane.

##### Type
 Double

##### Unit
 cm

##### Values

Greater than 0

##### Parent(s)

* [[disk.type|disk Parameters#disktype]]: ``flat``, ``vertically.extended``


**File:** [setup_disk.c](https://github.com/agnwinds/python/blob/master/source/setup_disk.c)


# Disk.type
Parameter defining whether there is a disk in the system

##### Type
 Enumerator

##### Values

<dl>
    <dt>none</dt>
    <dd>No disk</dd>
    <dt>flat</dt>
    <dd>Standard flat disk</dd>
    <dt>vertically.extended</dt>
    <dd>Vertically extended disk</dd>
</dl>

**File:** [setup_disk.c](https://github.com/agnwinds/python/blob/master/source/setup_disk.c)


## Disk.rad_type_to_make_wind
Multi-line description, must keep indentation.

##### Type
 Enumerator

##### Values

<dl>
    <dt>bb</dt>
    <dd>Multi-line description, must keep indentation.
</dd>
    <dt>models</dt>
    <dd>Multi-line description, must keep indentation.
</dd>
</dl>

##### Parent(s)

* [[Disk.type|Disk Parameters#disktype]]: ``flat``, ``vertically.extended``


**File:** [setup_disk.c](https://github.com/agnwinds/python/blob/master/source/setup_disk.c)


## Disk.radiation
Multi-line description, must keep indentation.

##### Type
 Boolean(yes/no)

##### Parent(s)

* [[Disk.type|Disk Parameters#disktype]]: ``flat``, ``vertically.extended``


**File:** [setup_disk.c](https://github.com/agnwinds/python/blob/master/source/setup_disk.c)


### Disk.temperature.profile
The choice of disk temperature profile

##### Type
 Enumerator

##### Values

<dl>
    <dt>standard</dt>
    <dd>A Shakura - Sunyaev  disk, with a hard inner boundar</dd>
    <dt>readin</dt>
    <dd>Read the profile in from a file; the user will be queried for the name of the file</dd>
    <dt>yso</dt>
    <dd>YSO???</dd>
    <dt>analytic</dt>
    <dd>DEPRECATED??? A profile designed for the situation where the disk is being illuminated by star</dd>
</dl>

##### Parent(s)

* [[Disk.radiation|Disk Parameters#diskradiation]]: ``True``


**File:** [setup_disk.c](https://github.com/agnwinds/python/blob/master/source/setup_disk.c)


#### Disk.mdot
The mass transfer rate in the disk when considering a standard Shakura-disk.

##### Type
 Double

##### Unit
 M☉/year

##### Parent(s)

* [[Disk.temperature.profile|Disk Parameters#disktemperatureprofile]]: ``standard``
**File:** [setup_disk.c](https://github.com/agnwinds/python/blob/master/source/setup_disk.c)


#### Disk.T_profile_file
When the user chooses to read in the temperature profile as a
function of radius, the user is asked the name of the file that
contains the desired profile.

##### Type
 String

##### Parent(s)

* [[Disk.temperature.profile|Disk Parameters#disktemperatureprofile]]: ``readin``
**File:** [setup_disk.c](https://github.com/agnwinds/python/blob/master/source/setup_disk.c)


## Disk.z1
For a vertically extended the disk, the height of the disk is
set to be :ref:`Disk.z0` * :ref:`Disk.radmax` * (r/:ref:`Disk.radmax`)**Disk.z1 where Disk.z1
is the power law index

##### Type
 Double

##### Values

Greater than 0

##### Parent(s)

* [[Disk.type|Disk Parameters#disktype]]: ``vertically.extended``
**File:** [setup_disk.c](https://github.com/agnwinds/python/blob/master/source/setup_disk.c)


## Disk.z0
Fractional height at maximum radius.  The physical height at the
outer disk will be this * :ref:`Disk.radmax`.

##### Type
 Double

##### Values

Greater than 0

##### Parent(s)

* [[Disk.type|Disk Parameters#disktype]]: ``vertically.extended``
**File:** [setup_disk.c](https://github.com/agnwinds/python/blob/master/source/setup_disk.c)


# Disk.rad_type_in_final_spectrum
Multi-line description, must keep indentation.

##### Type
 Enumerator

##### Values

<dl>
    <dt>bb</dt>
    <dd>Multi-line description, must keep indentation.
</dd>
    <dt>models</dt>
    <dd>Multi-line description, must keep indentation.
</dd>
    <dt>uniform</dt>
    <dd>Multi-line description, must keep indentation.
</dd>
</dl>

##### Parent(s)

* [[Spectrum_cycles|Spectrum_cycles Parameters#spectrum_cycles]]: Greater than or equal to 0


**File:** [python.c](https://github.com/agnwinds/python/blob/master/source/python.c)


