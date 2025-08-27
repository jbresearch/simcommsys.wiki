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

This document describes the prerequisites for checking out, building, and
developing SimCommSys on [Linux](#linux) and [Windows](#windows).
Tagged stable versions should always be tested to compile and run on all
supported operating systems and development environments.


## Linux Setup <a name="linux"></a>

The reference Linux setup is an Ubuntu 24.04 LTS (64-bit) server system with:
- GCC
- GNU Make
- Boost

These are all available as packages on the standard Ubuntu repositories.
More recent versions of the above software may also work, but would not
have been tested.
In particular, we have found that major changes in compiler versions often
break the build in subtle ways.
This is most often due to a change in interpretation or support of the C++
standard, and generally requires very minor fixes.
Effort is made to support the default compiler version in the most recent Ubuntu
LTS version, even if we have note yet migrated the reference setup to that
version.
Optional components include development versions of:
- OpenMP compiler support for G++
- OpenMPI
- GNU MP
- CUDA (as available in the NVIDIA repository)

The code base is meant to be edited using an IDE; on both Linux and Windows,
development uses VS Code (latest version) from the Microsoft repository.

For interpreting and plotting simulation results, a library and scripts are
provided in Python. These require:
- Python 3
- Matplotlib
- NumPy
- SciPy

### Installing the Necessary Software

Installing prerequisites is very simple if you are working with the reference
Ubuntu LTS setup.
If you are starting from scratch, download the necessary [ISO from
Canonical](http://www.ubuntu.com/download/server).
Next, add the UM repository as follows:

```
folder=https://packages-ict.research.um.edu.mt/pool/main/u/um-repositories/; file=$(curl -s -L ${folder} |grep -o 'um-repositories_24\.04\.[0-9]*_all\.deb' |head -1); tmpfile=$(mktemp) && curl -s -L ${folder}${file} -o ${tmpfile} && sudo dpkg -i ${tmpfile} && rm -f ${tmpfile}
```

Once this has been done, update the package lists and install the meta-package,
automatically installing the necessary dependencies for SimCommSys development.

```
# once we're done, update the package lists
sudo apt update
# install the meta-packages
sudo apt install um-project-simcommsys
```

### Setting up

TODO: Instructions in this section are obsolete, and need to be updated.

To simplify starting simulations, add `/path_to_simcommsys/Scripts/Server`
to your shell search path. For example, for bash, add
```
# add the SimCommSys server scripts folder to path
PATH="/path_to_simcommsys/Scripts/Server:$PATH"
```
to the `.bashrc` file in your home directory.

To use the provided results plotting scripts, you also need to set `PYTHONPATH`
as follows:
```
export PYTHONPATH="/path_to_simcommsys/PyShared:$PYTHONPATH"
```
If you use bash then simply add the above to your `.bashrc`.
For any other shell, please refer to the shell's documentation.

### Other Linux Distributions

The code base is meant to be as platform-independent as possible.
However, the varying support of standard C++ and other odd differences
between compilers mean that untested platforms may cause problems.
If you find any such issues, kindly let us know, preferable including a pull request with a minimal set of changes to make things work.

## Windows Setup <a name="windows"></a>

Windows is supported through
[WSL](https://learn.microsoft.com/en-us/windows/wsl/install). Follow the
instructions from Microsoft to install WSL with the default latest Ubuntu LTS
distribution. Then continue with the instructions for [Linux](#linux)
