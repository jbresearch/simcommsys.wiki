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

This document describes how to connect an existing local repository to a new
remote. This procedure is necessary to update local repositories following the
migration of the development server, as follows:
- the old development repository at
   `ssh://git@guinevere.res.um.edu.mt:2222/simcommsys.git`
- the new development repository at
   `ssh://git@dsrg-ict.research.um.edu.mt:2222/simcommsys/simcommsys.git`


## Method

1. Determine the names of the existing remotes (we're interested in the old
   development repository):

   ```
   git remote -v
   ```

   This should return a list of names and addresses, similar to:

   ```
   blessed	git@github.com:jbresearch/simcommsys.git (fetch)
   blessed	git@github.com:jbresearch/simcommsys.git (push)
   origin	ssh://git@guinevere.res.um.edu.mt:2222/simcommsys.git (fetch)
   origin	ssh://git@guinevere.res.um.edu.mt:2222/simcommsys.git (push)
   ```

1. Remove the old repository:

   ```
   git remote rm origin
   ```

1. Add the new repository:

   ```
   git remote add origin ssh://git@dsrg-ict.research.um.edu.mt:2222/simcommsys/simcommsys.git
   ```

1. Synchronize with the new repository:

   ```
   git fetch origin
   ```

1. Check again the names of the configured remotes (we want to confirm that the
   new development repository is listed instead of the old one):

   ```
   git remote -v
   ```

   This should return a list of names and addresses, similar to:

   ```
   blessed	git@github.com:jbresearch/simcommsys.git (fetch)
   blessed	git@github.com:jbresearch/simcommsys.git (push)
   origin	ssh://git@dsrg-ict.research.um.edu.mt:2222/simcommsys/simcommsys.git (fetch)
   origin	ssh://git@dsrg-ict.research.um.edu.mt:2222/simcommsys/simcommsys.git (push)
   ```
