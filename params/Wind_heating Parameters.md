# Wind_heating.extra_processes
Multi-line description, must keep indentation.

##### Type
 Enumerator

##### Values

<dl>
    <dt>adiabatic</dt>
    <dd>Multi-line description, must keep indentation.
</dd>
    <dt>both</dt>
    <dd>Multi-line description, must keep indentation.
</dd>
    <dt>none</dt>
    <dd>Multi-line description, must keep indentation.
</dd>
    <dt>nonthermal</dt>
    <dd>Multi-line description, must keep indentation.
</dd>
</dl>

**File:** [setup.c](https://github.com/agnwinds/python/blob/master/source/setup.c)


## Wind_heating.kpacket_frac
Multi-line description, must keep indentation.

##### Type
 Double

##### Unit
 None

##### Values

Condition e.g. greater than 0 or list e.g. [1, 2, 5]

##### Parent(s)

* [[Wind_heating.extra_processes|Wind_heating Parameters#wind_heatingextra_processes]]: ``nonthermal``, ``both``

* [[Line_transfer|Line_transfer Parameters#line_transfer]]: ``macro_atoms``, ``macro_atoms_thermal_trapping``


**File:** [setup.c](https://github.com/agnwinds/python/blob/master/source/setup.c)


## Wind_heating.extra_luminosity
This is a very special option put in place for modelling FU Ori stars, and should be used with extreme caution. Determines the shock factor.

##### Type
 Double

##### Values

Condition e.g. greater than 0 or list e.g. [1, 2, 5]

##### Parent(s)

* [[Wind_heating.extra_processes|Wind_heating Parameters#wind_heatingextra_processes]]: ``nonthermal``, ``both``


**File:** [setup.c](https://github.com/agnwinds/python/blob/master/source/setup.c)


