<!--
Copyright (c) 2010-2013 Johann A. Briffa

This file is part of SimCommSys.

SimCommSys is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

SimCommSys is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with SimCommSys.  If not, see <http://www.gnu.org/licenses/>.
-->

**Authors:** Stephan Wesemeyer, Johann A. Briffa

TODO: Instructions in this page are obsolete, and need to be updated.

This document describes how to set up the development environments
on [Linux](#linux) and [Windows](#windows) systems.

## Assumptions

1. You have installed all required software
   (c.f. [[Installing Prerequisites]]).
1. You have cloned and checked out the SimCommSys repository locally to
   `/path_to_simcommsys/` (c.f. [[Checking out the Source Code]]).
1. Your working SimCommSys directory is up to date by using
   `git pull`.

## IDE Setup on Linux <a name="linux"></a>

The currently supported IDE on Linux is Eclipse (or equivalently NVIDIA
Nsight Eclipse Edition), which will need to be configured as follows:

1. Start Eclipse and choose your local repository as the location for your
workspace.
1. Close the welcome screen.
1. Import the JAB code style file:
   - Select Window->Preferences->C/C++->Code Style->Import
   - Browse to `Code Style/JAB C++ Code Style.xml`
   and click OK followed by Apply & then OK again.
1. Import the various projects in your branch by selecting
   File->Import->General->Existing Projects into Workspace & clicking Next,
   (you should now be in the root direcory of the project) & clicking finish.
   Initially, the most important projects to import are the following:

   ```
   Libraries/
      Libbase/
      Libcomm/

   SimCommsys/
      CSdecode/
      CSencode/
      CStransmit/
      CSfullcycle/
      SimCommsys/
      QuickSimulation/
   ```

   It is safe to import all projects but initially this should be more
   than sufficient.
1. Use `Ctrl-B` to compile the whole project. There should be no compilation
   problems.
1. If the version control information is not accessible through Eclipse, you
   will need to associate the Eclipse projects with their version control metadata.
   To do this, right-click on each project and select Team.
   If you get presented with 2 options (Apply Patch/Share Project), select
   Share Project and accept the following screens.

You are now set up!
Important Eclipse shortcuts:
   - `Ctrl-Shift-F`: format the current file (according to the coding style)
   - `Ctrl-B`: build all
   - `Ctrl-s`: save
   - `Ctrl-o`: show outline of class
   - `Ctrl-Space`: command completion
   - `Ctrl-Shift-r`: open resource


## IDE Setup on Windows <a name="windows"></a>

The current supported IDE for Windows is Microsoft Visual Studio 2010.
Setup is covered in [[Installing Prerequisites]], as it is also required for
building the project within Visual Studio.
