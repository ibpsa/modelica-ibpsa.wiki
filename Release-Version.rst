Making a release
================

Making a new release requires administrator permission.

Modelica library
----------------

To make a release of the Modelica library, proceed as follows:

#. Merge all changes to the ``release`` branch.
#. On the ``release`` branch, update the first lines in the file
   ``Annex60/package.mo``, such as

   .. code-block:: modelica

      annotation (
      version="1.0",
      versionBuild=2,
      versionDate="2011-11-04",
      dateModified = "2011-12-08",
      uses(Modelica(version="3.2")),
      conversion(
        from(version="0.12",
             script="modelica://Annex60/Resources/Scripts/Dymola/ConvertModelica_from_0.12.0_to_0.13.mos")),

   Use ``versionBuild=0`` prior to any release, ``versionBuild=1`` for
   the first release of a version, and increment it for every release of
   a bug fix that is compatible with previous releases of the same
   version number.

   The keyword ``versionDate`` is only changed when ``version`` changes. A
   new ``versionBuild`` does **not** change ``versionDate``, but it does
   update ``dateModified`` in the format above, which can be processed by
   Modelica tools.

#. On the ``release`` branch, change ``README.md`` to update the line

   .. code-block:: modelica

      Download [Annex60 Library 1.4 build 1 (2013-01-31)](https://github.com/lbl-srg/modelica-buildings/archive/v1.4+build.1.zip)

#. Make sure that the conversion script, such as
   ``ConvertModelica_from_0.12.0_to_0.13.mos``, contains all update
   commands.
#. Run the script ``bin/checkRelease.py`` to check for invalid syntax.
#. Run the `unit tests <Unit-Tests>`_.
#. Update the user guide by typing
    
   .. code-block:: bash

      cd Annex60/Resources/Documentation/userGuide
      make html
      make linkcheck
      make copytowww

#. On the ``release`` branch, regenerate the ``help`` files from
   Dymola.
#. Run 

   .. code-block:: bash

      ../bin/cleanHTML.py

   and commit the new files.

#. Run the script ``makeRelease.py`` with arguments such as

   .. code-block:: bash

      makeRelease.py --version 1.0 --build 1

#. Copy the files to the web server using the script
   ``postAnnex60TagToSrg.sh``.
#. Update http://simulationresearch.lbl.gov/modelica/Download.
#. Update the web link using
   
   .. code-block:: bash

      cd /usr/local/www/simulationresearch/modelica/releases
      rm latest
      ln -s vX.Y+build.Z latest

#. Prepare next development version by:
#. Adding a new ``ReleaseNotes`` package to ``Annex60/package.mo``.
   Use this `template <ReleaseNotes-Template>`_.
#. Update in ``Annex60/package.mo`` the section

   .. code-block:: modelica

      annotation (
      version="1.1",
      versionBuild=0,
      versionDate="2011-11-04",
      dateModified="2011-12-07",
      uses(Modelica(version="3.2")),

#. Update in the same file

   .. code-block:: html

      annotation (Documentation(info="<html>
      <p>
      This section summarizes the changes that have been performed
      on the Annex60 library.
      </p>
      <p>
      <ul>
      <li>
      <a href="modelica://Annex60.UsersGuide.ReleaseNotes.Version_1_4_build1">
      Version 1.4 build1</a>(xxx, 2013)
      </li>
      </li>

#. To change back to the ``master`` branch, type

   .. code-block:: bash

      git checkout master


User Guide
----------

To update only the user guide, proceed as follows:

#. Type

   .. code-block:: bash

      git checkout master
      git pull
      cd Annex60/Resources/Documentation/userGuide

#. Either type

   .. code-block:: bash

      make dist

   or 

   .. code-block:: bash

      make html
      make linkcheck
      make copytowww

   The second form can be used if ``make linkcheck`` reports broken links because
   links point to
   http://simulationresearch.lbl.gov/modelica/releases/latest/help/Annex60.html
   and hence files that were added to the current release may not yet be
   posted under ``latest``.

