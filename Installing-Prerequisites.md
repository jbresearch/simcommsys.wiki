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
- GCC (`g++`)
- GNU Make (`make`)
- Boost (`libboost-all-dev`)

These are all available as packages on the standard Ubuntu repositories.
Support for Ubuntu 22.04 LTS is also currently maintained.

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
- OpenMP compiler support for G++ (already present)
- OpenMPI (`libopenmpi-dev`, `openmpi-bin`)
- GNU MP (`libgmp-dev`)
- CUDA (`cuda-toolkit` in the NVIDIA repository)

The code base is meant to be edited using an IDE; on both Linux and Windows,
development uses VS Code (latest version) from the Microsoft repository.

For interpreting and plotting simulation results, a library and scripts are
provided in Python. These require:
- Python 3 (`python3`)
- Matplotlib (`python3-matplotlib`)
- NumPy (`python3-numpy`)
- SciPy (`python3-scipy`)

### Installing the Necessary Software

Installing prerequisites is very simple if you are working with the reference
Ubuntu LTS setup.
If you are starting from scratch, download the necessary [ISO from
Canonical](http://www.ubuntu.com/download/server).
Next, add the UM repository as follows:

```
u="https://packages-ict.research.um.edu.mt/pool/main/u/um-repo/"; \
    f=$(curl -sL "$u" | grep -o 'href="[^"]*\.deb"' | sed 's/href="//;s/"//' | \
        grep "$(lsb_release -rs)" | sort -V | tail -n 1); \
    if [ -n "$f" ]; then \
        echo "Downloading $f..." && \
            t=$(mktemp --suffix=.deb) && \
            curl -L "$u$f" -o "$t" && \
            sudo apt-get install -y "$t"; \
            rm "$t"; \
    else \
        echo "No matching package found."; \
    fi
```

Once this has been done, update the package lists and install the meta-package,
automatically installing the necessary dependencies for SimCommSys development.

```
sudo apt update
sudo apt install um-project-simcommsys
```

### Setting up

The recommended way to use SimCommSys is through
[simcommsys-utils](https://github.com/jbresearch/simcommsys-utils).

### Other Linux Distributions

The code base is meant to be as platform-independent as possible.
However, the varying support of standard C++ and other odd differences
between compilers mean that untested platforms may cause problems.
If you find any such issues, kindly let us know, preferable including a pull
request with a minimal set of changes to make things work.

## Windows Setup <a name="windows"></a>

Windows is supported through WSL. Follow the [instructions from Microsoft to
install WSL](https://learn.microsoft.com/en-us/windows/wsl/install) with the
default latest Ubuntu LTS distribution. Then continue with the instructions for
[Linux](#linux)
