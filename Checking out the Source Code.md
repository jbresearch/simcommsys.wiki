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

**Authors:** Johann A. Briffa

This document describes the development workflow used in SimCommSys and
includes instructions for contributing to the project.

**TODO:** Update to reflect origin/blessed workflow

In order to access the git repository you need to generate yourself a SSH
key pair, and provide Johann A. Briffa with the public key.

1. Create a key pair by calling
```
ssh-keygen
```
1. Provide Johann A. Briffa with the public key component (this will be in
\c ~/.ssh/id_rsa.pub unless you have specified a different location) so that
he can set you up on the repository.
You will be provided with a user id that determines your personal branch
namespace - the current convention is to use initials, e.g. jab.
1. Once you are set up, change into your git development directory (for
example, a folder called 'git' under your home directory)
```
cd ~/git
```
1. clone the repository:
```
git clone ssh://git@guinevere.res.um.edu.mt:2222/simcommsys.git
```
1. SimCommSys follows a centralized workflow with a single shared repository,
where the master branch is writable only by the project maintainer.
Any development should happen in separate branches; to share work with
other developers, you can push your own branches within your personal branch
namespace.
1. For example, you create and start using a (local) branch \c development
with:
```
git branch development
git checkout development
```
You can replace \c development with any appropriate branch name.
1. This is followed by development work within this branch, committing changes
as you go.
Up to this point, any commits are only to your local repository clone.
1. To share your work with other developers (including the project maintainer),
push your branch to the shared repository within your personal namespace.
For example:
```
git push origin development:personal/uid/development
```
where 'uid' should be changed to your user id, and it is assumed that 'origin'
is the name of the remote repository (this is the default).
This will push your local \c development branch to the shared repository
as branch name \c personal/uid/development.
You may create as many branches as needed under the \c personal/uid/ namespace.
1. Typically this is followed by a pull request to the maintainer (or any
other developers with whom you wish to share the work).
When the work is mature, the maintainer will merge this into the master branch.


## Coding Conventions and Formatting

Conventions for code formatting that are used within this project include:
- Use of spaces rather than tabs in text files; tabs, when present, should
   be replaced by spaces.
- Indenting using 3-space, at all levels
- Indenting braces, which are to be usually on separate lines
- Wherever possible, lines should be kept to less than 80 characters width;
   please use line-breakers only where strictly necessary
- Doxygen documentation should use '\' to indicate keywords; short-style
   comment forms should only be used where a brief description only is to
   be given.

Please set your editor preferences accordingly; for Eclipse and Visual
Studio these can be found under 'Code Style'.
When adding to or modifying existing code, please keep to the coding style
already present, as far as possible, unless this is already non-conforming.
Setting your editor preference helps avoid needless automatic editing, which
complicates merges.
Edits which are primarily sylistic should be committed separately.
