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

**NOTE:** Windows is usually a second-class citizen and the main development
branch may not always compile.
Main development takes place on Linux and effort is made to ensure that the
main development branch compiles and works.
Tagged stable versions, however, should always be tested to compile and run
on all supported operating systems and development environments.


## Linux Setup <a name="linux"></a>

The reference Linux setup is an Ubuntu 14.04 LTS (64-bit) server system with:
- G++ 4.8.2
- GNU Make 3.81
- Boost 1.54.0 (development version)

These are all available as packages on the standard Ubuntu repositories.
Note that for Boost, the 'Program Options' optional component is required.
It is suggested that all optional components are installed, as these may be
used in future versions of SimCommSys.
More recent versions of the above software may also work, but would not
have been tested.
In particular, we have found that major changes in compiler versions often
break the build in subtle ways.
This is most often due to a change in interpretation or support of the C++
standard, and generally requires very minor fixes.
Optional components include development versions of:
- OpenMP compiler support for G++
- OpenMPI 1.6.5
- GNU MP 5.1.3
- CUDA 6.5

The code base is meant to be edited using an IDE; on Linux, development uses:
- Eclipse 3.8.1 with the C Development Toolkit (CDT)
- An equivalent alternative is to use NVIDIA Nsight Eclipse Edition
- EGit plugin for git integration (optional)
- Eclox plugin for Doxygen integration (optional)

For interpreting and plotting simulation results, a library and scripts are
provided in Python. These require:
- Python 2.7.6
- iPython interpreter (recommended)
- Matplotlib 1.3.1
- NumPy 1.8.2
- SciPy 0.13.3

### Installing the Necessary Software

TODO: Instructions in this section are obsolete, and need to be updated.

Installing prerequisites is very simple if you are working with the reference
Ubuntu 14.04 LTS (64-bit) server.
If you are starting from scratch, download the necessary ISO from Canonical
(http://www.ubuntu.com/download/server).
Next, add the following third-party repository.

```
# Johann A. Briffa's repo (for the development meta-packages):
echo "deb http://guinevere-ict.research.um.edu.mt/packages/ trusty main" | sudo tee /etc/apt/sources.list.d/jb.list
wget -q -O - http://guinevere-ict.research.um.edu.mt/keys/jabriffa-C44F0EA9.pub | sudo apt-key add -
```

Once this has been done, update the package lists and install the meta-package,
automatically installing the necessary dependencies for SimCommSys development.

```
# once we're done, update the package lists
sudo aptitude update
# install the meta-packages
sudo aptitude install jbdevelopment
```

### Setting up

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

### Installing Boost Manually

If the version of Boost in your OS repos is too old (or if you do not have
the authority to install packages), it is possible to install this locally
(in your home directory) with the following commands, replacing the version
as needed:

```
svn co http://svn.boost.org/svn/boost/tags/release/Boost_1_54_0
cd Boost_1_54_0
./bootstrap.sh --prefix=$HOME
./b2 install
```

Of course you will need to add the local folders into your compiler and
linker search paths, using (for bash):

```
export LIBRARY_PATH=$HOME/lib:$LD_LIBRARY_PATH
export C_INCLUDE_PATH=$HOME/include:$C_INCLUDE_PATH
export CPLUS_INCLUDE_PATH=$HOME/include:$CPLUS_INCLUDE_PATH
```

### Other Linux Distributions

The code base is meant to be as platform-independent as possible.
However, the varying support of standard C++ and other odd differences
between compilers mean that untested platforms may cause problems.
We document here the platforms currently in use (in addition to the reference
platform documented earlier):
- **Albert:** Scientific Linux 5.7 (Boron) with G++ 4.3.4 and Boost 1.47.0 (manually installed)


## Windows Setup <a name="windows"></a>

The current supported IDE for Windows is Microsoft Visual Studio 2010.
It is recommended to use the Premium or Ultimate edition, as these contains
the useful profiling tools.
Installing this is simply a matter of:
- Downloading the DVD and installing it.
- Downloading the latest service pack (currently SP1) and installing it.
- Downloading the MSDN Library documentation and installing it.

If you have an MSDN or MSDNAA subscription, DVDs to install the above may
be obtained there.

### Installing Boost

Windows development also requires the development Boost libraries to be
installed.
However, since the Solution may be built either as 32-bit (Win32) or 64-bit
(x64), you need two versions for the Boost libraries, one for each platform.
The location of the Boost root directory should be pointed to by the
environmental variable `BOOST_ROOT`.
The 32-bit libraries are assumed to be under `BOOST_ROOT/lib32-msvc-10.0`,
whereas the 64-bit libraries are assumed to be under
`BOOST_ROOT/lib64-msvc-10.0`.
You have two options to install Boost, either a manual installation that
involves building the package locally (this may take quite some time to
build), or by downloading pre-built binaries (recommended).

#### Installation of Boost using Pre-Built Libraries

**Note:** This has been tested last with Boost 1.55.0.

1. Download the Windows pre-built libraries from
`http://www.boost.org/users/download/`. For Visual Studio 2010 choose an
`msvc-10.0` version.  Download either the 32-bit and/or 64-bit installers
as appropriate.
1. Simply execute the installer and set the environment variable `BOOST_ROOT`
to point to the installation folder.

#### Manual Boost Installation

**Note:** This has been tested last with Boost 1.54.0.

1. Download the distribution from `http://www.boost.org/users/download/`.
It is recommended to use the same version as in Linux builds.
1. Extract this to a suitable folder
(e.g. `C:\Program Files\boost`).
This will create a subfolder according to the version installed
(e.g. `C:\Program Files\boost\boost_1_54_0`).
1. Set the `BOOST_ROOT` environment variable to this folder; in Windows 7 and
above this can be done through the 'Edit environment variables for your account'
link available through the start menu.
1. Open a terminal and go into this folder. To prepare the installation process
run `bootstrap.bat`.
1. In order to build the binaries for the 64-bit version of Boost, issue

   ```
   bjam --toolset=msvc-10.0 address-model=64 --build-type=complete stage
   ```

   Then move the contents of `stage\lib` to `lib64-msvc-10.0`.
1. Between builds remove the directories `bin.v2` and `stage`.
1. For the 32-bit version, you need the command

   ```
   bjam --toolset=msvc-10.0 --build-type=complete stage
   ```

   Then move the contents of `stage\lib` to `lib32-msvc-10.0`.

### Setting up

Style setup is done by importing `JAB C++ Code Style.vssettings` through
Tools->Import and Export Settings. Note that doing so will change the code
style settings throughout the installation of Visual Studio. If you work
with multiple projects make sure you have a simple way to revert to the
style settings from other projects (e.g. by saving your current settings,
so you can easily reload them).

It is also important to load the macro file `SimCommSys.vsmacros` so that
Visual Studio can link with the appropriate Boost library and for the
executables to be properly tagged with the branch label.
To load this macro file select the menu command Tools->Macros->Load Macro
Project.
A warning dialog box is displayed once the macro is selected.
Choose "Enable event handling code" so as to enable the functionality of
this macro.

**Note:** The macro file includes also a macro that stops the build process
when a build error is encountered.  The normal behaviour of Visual Studio
is to proceed with the build process.  With a Solution with lots of projects
this could be a problem.
