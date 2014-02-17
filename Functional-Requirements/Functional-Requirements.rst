Physical Resolution
-------------------

Physics to be modeled include: 

* Pressure driven flow, using a
  quadratic relation with linearization near zero.
* Air damper models
  and valve models with leakage flow.
* Dynamics of sensors, approximated
  by a first order element, and of actuators.
* Pumps and fans with the
  pressure-flow relation based on parameterizable performance curves.
* Air with CO2 and humidity concentration, and water, based on the
  `Modelica.Media <http://www.modelica.org/events/modelica2006/Proceedings/sessions/Session6b1.pdf>`_
  library. 
* Transport delay in fluid flow networks. In a first version,
  this will be approximated by a first order delay; with a plug flow model
  being added later as needed. 
* Adiabatic cooling using a cooling tower
  or an air humidifier. 
* Cooling coil with water vapor condensation and
  heating coil. 
* Chiller with variable frequency drive.

The models are based on the
`Modelica.Fluid <http://dx.doi.org/10.3384/ecp09430077>`_ library.

Currently, out of scope are modeling of: 

* Refrigerants, including two-phase flow. 
* Package transmission in communication networks. See
  also the Modelica library presented in `Simulation of Distributed Automation Systems in Modelica <http://www.modelica.org/events/modelica2008/Proceedings/sessions/session1d3.pdf>`_
  by Wagner, Liu and Frey.

Temporal Resolution
-------------------

Different model idealizations will be used: Some models will resolve
dynamics with characteristic time constants in the order of seconds,
whereas other models will only take slower dynamics into account, or in
the limiting case, be steady-state models. What model will be developed
depends on the use case and the requirements needed for the particular
use case (such as for thermal energy management or design of local
feedback control).

Where applicable, a model user should be able to use a dynamic or a
steady-state model.

Software Interface
------------------

To be able to model a building's thermal response in EnergyPlus and to
model supervisory controls in MATLAB/Simulink or in Ptolemy II,
interfaces need to allow linking Modelica models to other simulators
using 

* Functional Mockup Units,
* the `Building Controls Virtual Test Bed <http://simulationresearch.lbl.gov/bcvtb>`_, and
* direct coupling through Python 2.7 embedded in Modelica.

Post-Processing
---------------

To automate post processing, we will provide Python scripts that can
extract time series from the Dymola generated output file and from
EnergyPlus generated CSV files.

Unit Tests
----------

To test component models and to provide to other users examples for
possible model use, for each component model there will be a test model
that illustrates the component use and that can be automatically run
from a Dymola script for unit testing.

See `unit test implementation <Unit-Tests>`_.

Boundary Conditions
-------------------

To use TMY3 weather data, a script will be developed that converts TMY3
weather data, obtainable from the
`EnergyPlus <http://www.eere.energy.gov/buildings/energyplus/cfm/weather_data3.cfm/region=4_north_and_central_america_wmo_region_4/country=1_usa/cname=USA>`_
weather data web site, to a format that can be efficiently processed by
Modelica.

Implementation of Model Equations
---------------------------------

For computational efficiency, model equations shall were possible be
differentiable and have a continuous first derivative.

Whenever possible, a Modelica tool should not have to do numerical
differentiation.

Miscellaneous Requirements
--------------------------

All models will exclusively use SI units.
