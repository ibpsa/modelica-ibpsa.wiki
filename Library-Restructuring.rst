Library Structure
=================

This page describes the design proposed in May 2017
for the new structure of the IBPSA library.
It is a design document meant to outline
and discuss the changes within the IBPSA library development
team.

The rationale for the change is that for users, as well as
for EnergyPlus/OpenStudio, the library should be closer
to what HVAC engineers typically deal with.
For example, we will need to have packages such as

.. code-block::

   Buildings.Air.Fans.xxx
                .Humidifiers.Steam_X
                            .SprayAirWasher_X
            .Water.Pumps.xxx

rather than

.. code-block::

   Buildings.Fluid.Movers.xxx
            .MassExchangers.SteamHumidifier_X
                           .SprayAirWasher_X

The rationale is to make it easier for users to find and use models, and
to avoid having to set the medium.

Having ``Air`` and ``Water`` parallel to ``Fluid``
is probably easiest to understand.

Also, we need some 4 ports models for air-to-water heat exchangers that have ports such as

.. code-block::

   wat_a  ---------  wat_b
         |         |
   air_b  ---------  air_a

rather than

.. code-block::

   port_a1 --------- port_b1
           |       |
   port_b2 --------- port_a2

as it is not obvious that index 1 is water and 2 is air.
Similarly, we will also need to have parameters such as
``mWat_flow_nominal`` rather than ``m1_flow_nominal``
(which is inherited from the base class)
as associating 1 with water and 2 with air is inconvenient.

Also, chillers and heat pumps would ideally have ports

.. code-block::

   con_a  ---------  con_b
         |         |
   eva_b  ---------  eva_a


Therefore, this issue is to add packages `IBPSA.Air` and `IBPSA.Water` and do the
following

1. Move models that can only work with one of the medium, such as
   the humidifier, to ``IBPSA.Air`` or ```IBPSA.Water`` (e.g., for the expansion vessel)
   and assign the respective media.
2. Extend, instantiate, or copy other models such as the ``Movers`` and some ``Sensors`` in
   ``IBPSA.{Air,Water}``,
   assign the respective media and copy the documentation
   (which is not ideal but needed so that the doc is together with the model).
   There are quite a few models that need to be in both packages,
   and some would need to be renamed.
   For example, a mover becomes a fan or pump.
 - Add new base classes to allow better port names such as `{air,wat}_{a,b}`.

Note that we will attempt that any *copied* model is copied with a script,
and will contain a clear identification that shows what the source of the file
is so that bug fixes need to be applied only once (at the source model)
and the files can be copied again. There should be one script that copies all
models, and this script can be part of the regression tests to ensure that any
upstream bugfixes are implemented in the downstream model.

We propose the following library structure (not all classes are shown, and the
top-level ``IBPSA`` is omitted):

.. code-block:

   .Fluid.Movers // keep as is
   .Fluid.Sensors // keep as is

   .Air.Fans        // copy all top-level fans
   .Air.Sensors     // copy all sensors
   .Air.Humidifiers // moved from .Fluid
   .Air.Actuators   // Move the Dampers and copy the motor
   .Air.HeatExchangers.ConstantEffectiveness  // Copied, for air to air
   .Air.HeatExchangers.ConstantEffectivenessWater  // Instantiates Air.HeatExchangers.ConstantEffectiveness
                                                   // with port names wat_a, air_a etc.

   .Water.Sensors  // copy all sensors except those that only make sense for air
   .Water.Boilers  // copied from .Fluid
   .Water.Actuators // Move the valves and copy the motor
   .Water.HeatExchangers.ConstantEffectiveness     // Copied, for water to water
   .Water.HeatExchangers.ConstantEffectivenessAir  // Copied from ConstantEffectivenessWater

The actual copying and search-replace will be done by a python script that
scans the library for vendor annotations.
For example, the file ``FlowControlled_dp.mo`` could contain

.. code-block:: modelica

   __IBPSA(target(name = IBPSA.Air.Fans.FlowControlled_dp,
                  extends(redeclare package Medium = Buildings.Media.Air,
                          dp_nominal = 500),
                  replace = ["fan or pump", "fan";
                           "Fan or pump", "Fan"]),
          target(name = IBPSA.Water.Pumps.FlowControlled_pd,
                 extends(redeclare package Medium = Buildings.Media.Water,
                         dp_nominal = 1000),
                 replace = ["fan or pump", "fan";
                           "Fan or pump",  "Fan"]));

where the ``extends`` statement will be copied into the declaration of
``extends IBPSA.Fluid.FlowControlled_dp(...)``,
and the ``replace`` will be a global search and replace applied to the new file.


Questions:

* Where should all the ``Movers.Examples`` be? Should we move, or copy,
  them to ``Air`` and ``Water`` based on the medium?


# Notes

1. If there is much code duplication, then the "original" source code
   could be put in a template, and we could generate the code as part of our
   development using for example http://www.makotemplates.org/ or
   http://jinja.pocoo.org/docs/2.9/.
   In this case, the continuous integration will include a test to make sure that
   all generated `.mo` files are up-to-date.
2. The style guide will be that domain specific models (such as a valve) is only
   in `IBPSA.Water`. Shared code such as the `Movers.FlowControlled_dp` is in `IBPSA.Fluid` from which it either is extended
   ```
     within IBPSA.Fan;
     model FlowControlled_dp "Fan with controlled head"
       extends IBPSA.Movers.FlowControlled_dp(
         redeclare replaceable package Medium = IBPSA.Media.Air);
     ...
   ```
   or, alternatively, `{Fluid.Movers, Air.Fans, Water.Pumps}.FlowControlled_dp`
   are generated from a template `Fluid/Movers/FlowControlled_dp.template`.
   As Modelica development is done quite interactive in an IDE,
   I think we should however avoid excessive use of templates as any change
   in `.mo` will need to be added back to the template file.

   Note that the Medium is replaceable so that it shows up in
   the parameter window and users can redeclare it or add trace substances `C`.

3. To avoid having to copy the info and revision section, we could have
   in `IBPSA/Air/Fans/FlowControlled_dp.mo`
   vendor annotations that will cause the info section to be copied
   and some text replace applied, such as
   ```
      __IBPSA(info(src = IBPSA.Fluid.Movers.FlowControlled_dp,
                   replace = ["fan or pump", "fan";
                              "Fan or pump", "Fan"])
   ```
   This way, users will see a complete info section, but there is only
   one source which can be edited in a Modelica IDE.
