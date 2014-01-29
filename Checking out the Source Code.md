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

This document describes the development workflow used in SimCommSys and
includes instructions for contributing to the project.
As a small project with few developers, SimCommSys uses a centralized workflow.
However, two repositories are kept:
- the public blessed repository:
   - clone: `git@github.com:jbresearch/simcommsys.git`
   - is publicly accessible
   - the project maintainer has write access and is responsible for
      pushing changes from the main shared development repository
- the main shared development repository:
   - clone: `ssh://git@guinevere.res.um.edu.mt:2222/simcommsys.git`
   - clone: `ssh://git@guinevere.res.um.edu.mt:22/simcommsys.git`
      (only from within the University of Malta firewall)
   - is accessible only to developers
   - each developer has write access to their personal branch namespace
   - the project maintainer has write access to the master branch
      and is responsible for merging changes

Current developers are:
- Johann A. Briffa (project maintainer)
- Stephan Wesemeyer
- Victor Buttigieg


## Assumptions

1. You have installed all required software
   (c.f. [[Installing Prerequisites]]).
1. You have configured your git client; at the very least:
   1. Set your identity:

      ```
      git config --global user.name "John Doe"
      git config --global user.email johndoe@example.com
      ```

      Note that this name and email address will be included in every git
      commit you make, making it public, so make sure it is correct and that
      you use an email address you are willing to make public.
   1. Check your settings:

      ```
      git config --list
      ```

## Developer Access

In order to access the git repository you need to generate yourself a SSH
key pair, and provide the project maintainer with the public key.

1. Create a key pair by calling `ssh-keygen`.
1. Provide the project maintainer with the public key component (this will
   be in `~/.ssh/id_rsa.pub` unless you have specified a different location)
   so that he can set you up on the repository.
1. You will be provided with a user id that determines your personal branch
   namespace - the current convention is to use initials, e.g. `jab`.
1. Once you are set up, change into your git development directory (e.g. a
   folder called `git` under your home directory) by calling `cd ~/git`.
1. clone the repository:

   ```
   git clone ssh://git@guinevere.res.um.edu.mt:2222/simcommsys.git
   ```

1. SimCommSys follows a centralized workflow where the master branch is
   writable only by the project maintainer.  Any development should happen
   in separate branches; to share work with other developers, push your own
   branches within your personal branch namespace.
1. For example, create and start using a (local) branch `development` with:

   ```
   git branch development
   git checkout development
   ```

   You can replace `development` with any appropriate branch name.
1. This is followed by development work within this branch, committing
   changes as you go. Up to this point, any commits are only to your local
   repository clone.
1. To share your work with other developers (including the project maintainer),
   push your branch to the shared repository within your personal namespace.
   For example:

   ```
   git push origin development:personal/uid/development
   ```

   where `uid` should be changed to your user id, and it is assumed that
   `origin` is the name of the remote repository (this is the default).
   This will push your local `development` branch to the shared repository
   as branch name `personal/uid/development`.
   You may create as many branches as needed under the `personal/uid/`
   namespace.
1. Typically this is followed by a pull request to the maintainer (or any
   other developers with whom you wish to share the work).
   When the work is mature, the maintainer will merge this into the master
   branch.

**Notes:**

1. Once you are done with work on a local branch `development` this can be
   deleted with:

   ```
   git branch -d development
   ```

   Git will complain if there are changes in the branch that have not been
   merged back to master, for safety.
1. To remove a remote branch `personal/uid/development`, this can be done with:

   ```
   git push origin :personal/uid/development
   ```

   Observe that this is effectively the same as pushing nothing locally onto
   the remote branch `personal/uid/development` on origin.
1. To check out a remote branch `personal/uid/development` on origin, when
   there is no equivalent local one, use:

   ```
   git checkout --track origin/personal/uid/development
   ```

   This creates a local branch `personal/uid/development` that tracks the
   remote branch and checks it out. If you want to change the name of the
   local branch use:

   ```
   git checkout -b development origin/personal/uid/development
   ```

   which creates a local branch `development` that tracks remote branch
   `personal/uid/development`.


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
