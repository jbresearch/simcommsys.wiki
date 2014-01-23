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

## Assumptions

1. You have cloned and checked out the SimCommSys repository locally to
   `/path_to_simcommsys/` (c.f. [[Checking out the Source Code]]).
1. You have built and installed SimCommSys as explained in
   [[Building and Installing SimCommSys]]


## Method

In order to profile your code, you need to follow these steps:

1. In `/path_to_simcommsys/` build the profile version of SimCommSys using,
   for example:

   ```
   make plain-install-main-profile
   ```

   This will build and install the profile version of the main targets
   without any optional libraries.
1. Create a folder somewhere else where you want to store the profiling
   information you are about to gather, for example:

   ```
   cd ~
   mkdir Profiling
   cd Profiling
   ```

1. execute the command you want to profile as you normally would but use the
   profile binary, for example:

   ```
   NameOfExecutable.<buildid>.profile <any required parameters>
   ```

   where:
   - `<buildid>` is the build identifier (e.g. `master` for the plain build
      on the main development branch)
   - `<any required parameters>` are the parameters you would usually pass to
      this program
1. This will produce a file called `gmon.out` containing the desired profiling
   information. To turn this binary file into human readable form, execute

   ```
   gprof `which NameOfExecutable.<buildid>.profile` gmon.out > NameOfExecutable_profile.txt
   ```

1. You can now open the `NameOfExecutable_profile.txt` in any editor and find
   out where your code spend most of its time.
