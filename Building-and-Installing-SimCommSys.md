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

**Author:** Johann A. Briffa

This document describes the pre-requisites for building and installing
SimCommSys on [Linux](#linux) and [Windows](#windows) systems.

## Assumptions

1. You have installed all required software
   (c.f. [[Installing Prerequisites]]).
1. You have cloned and checked out the SimCommSys repository locally to
   `/path_to_simcommsys/` (c.f. [[Checking out the Source Code]]).
1. Your working SimCommSys directory is up to date by using
   `git pull`.

## Build and Install on Linux <a name="linux"></a>

1. Build and install the SimCommSys binaries by running
```
make install
```
   in your `/path_to_simcommsys/` folder.
   This will build the debug and release versions of all (i.e. main and
   test sets) SimCommSys binaries, with all available optional libraries
   (i.e. OpenMP, OpenMPI, GnuMP, and CUDA).
   For other available options, run `make` on its own.
   Binaries are installed in the `bin.Arch/` directory in your home directory,
   where `Arch` depends on your CPU architecture (e.g. `bin.x86_64` for
   64-bit CPU/OS).
   If the folder does not exist, it will be created.
   Within this folder, the binaries adhere to the following naming convention:
   `name.branch.build` (e.g. `simcommsys.master.release` for the release
   build of the main simulator in the master branch).
1. Ensure you have `bin.Arch` in your shell search path.
   For example, for bash, on a 64-bit OS add
```
# add bin.x86_64 directory to path
PATH="$HOME/bin.x86_64:$PATH"
```
   to the `.profile` file in your home directory

## Build and Install on Windows <a name="windows"></a>

To install the 32-bit binaries right click on the "Install Win32" project
file under the folder Installer and choose "Install".
If this is greyed out, you need to build the solution first.
Make sure that you select the Win32 platform when doing so.
It is recommended that the binaries are installed under
`c:\Program Files (x86)\SimCommSys`,
which is the default option in this case.

To install the 64-bit binaries right click on the "Install x64" project file
under the folder Installer and choose "Install".
If this is greyed out, you need to build the solution first.
Make sure that you select the x64 platform when doing so.
It is recommended that the binaries are installed under
`c:\Program Files\SimCommSys`,
which is the default option in this case.
