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

Tasks identified to be done, in order of decreasing priority. We divide this
into two sections: the first is restricted to development concerns only, while
the second involves new features (i.e. tasks that reach a research objective).
It is good to annotate these by how important they are:
- **[Urgent]** fixes for bugs causing problems with plain build
- **[Important]** fixes for bugs causing problems with other builds
- **[High]** high-priority tasks that do not cause broken builds or erroneous
results.

Note that the first two refer to problems that cause broken builds or erroneous
results, and should be done before a merge to the master branch.

# Documentation

- [ ] Add user documentation explaining parameters accepted for every `commsys`
   component available (i.e. the list given in the paper) **[High]**
- [ ] Move the following from simcommsys wiki to blog posts, and keep link if
  needed:
  - Moving parts of an SVN repository into another repository
  - Connecting a local GIT repository to a new remote
- [ ] Ensure that multiple parameter input has been merged into
  personal/mmiz/development
- [ ] Go over simcommsys-utils code and ensure that it is updated to support the
  new multiple parameter interface
- [ ] Complete documentation for simcommsys-utils
- [ ] Review wiki for simcommsys-utils, particularly the Usage page
- [ ] Update simcommsys-wiki documentation:
  - [ ] Detail new dependencies
  - [ ] Detail new parameter input interface
  - [x] Remove details on Windows and instead include WSL setup instructions?
  - [ ] Any other changes in the branch
- [ ] Writing a simcommsys-utils wiki page for developing new executors (which
  will probably come in handy if you need to use anything other than SLURM).
- [ ] Recommended a new, more general JSON-based input language (need to
  document in the Wiki)

# Development

## Old todos

- [ ] Update handling of `SIMCOMMSYS_VERSION` so that source files that use it
   get recompiled whenever the contents of this string changes **[High]**
- [ ] Refactor `codec_softout_mapped` and `codec_reshaped` to take base class by
   serialization rather than as a template parameter
- [ ] Remove `mapper` class from `commsys` objects; replace functionality with
   the use of `codec_softout_mapped`

## Immediate

### Johann

- [x] To consider changing binary tag to <git-tag>-<last 8 digits of commit
  hash>.
- [x] Make simcommsys-utils public github instance.
- [x] Update simcommsys-utils history and public instance
- [x] Make wiki public
- [x] Remove typedefs of fixed-size integers, use std defs instead
- [x] Switch over to std math functions instead of defs in config.h
- [x] Check what needs to be removed from .gitignore
- [ ] Debug `make all`; when running in parallel it gives some errors.
- [ ] Consider changing default spacers for vector/matrix serialize
- [ ] Select a set of old simulator files to ensure that simcommsys works as
  expected
- [ ] Test these out on GPU and CPU version where available
- [ ] Test introductory paper simulations and verify documentation
- [ ] Eventually start working on more complete integration testing
- [ ] ldpc - replace length_n and dim_pchk with calls to alist cols() and rows()
- [ ] Update for consistent naming:
  - simcommsys: version.buildid, simcommsys-utils: tag / simcommsys_tag
  - simcommsys: release, simcommsys-utils: build_type / simcommsys_type
  - check whether these can be combined (probably yes to a point in simcommsys,
    but also check simcommsys-utils)
- [ ] make sure build process can cater for installing to a specific (local)
  folder
- [ ] simcommsys - move stop condition logic to simcommsys-utils, and make
  simcommsys take one or more specific operating points to simulate in that
  order. this facilitates giving a set of user-defined points, or different grid
  traversal methods, etc. (need to think about how this affects results file
  interface, particularly for concurrent access)
- [ ] consider the use of a database for results storage (e.g. SQLite / DuckDB)
- [x] Use the UM repositories for prerequisites
- [ ] simcommsys - add facility to specify which variables need to converge
  (right now it's all of them)
- [ ] simcommsys - add facility to specify which variables to keep (right now
  it's all of them)
- [ ] add non-blind embedder in libcomm, to implement QKD
- [ ] remove OSARCH in build system, and choose a better target location

### Mark

- [x] Remove Windows IFDEFs
- [x] Remove uint128 and int128 typedefs
- [ ] Remove old scripts under Scripts/Server and Scripts/Client if these are
  outdated
- [x] Go over Scripts/Development and see what should be removed/updated.
- [ ] Update Scripts/Utils/canonicalize.py to use Python3
- [ ] Review Scripts/Utils and see what we want to keep and what we don't
- [ ] Canonicalize system files under Examples/TestCases
- [ ] Make sure all Examples run correctly
- [ ] Update plotting script in Examples/IntroductoryPaper
- [x] Update references to simcommsys-utils to use github instance.
- [ ] Go over results library in simcommsys-utils
  - [ ] document
  - [ ] add functions from PyShared that are relevant
  - [ ] add CLI command to convert old text format to new JSON format
- [ ] Check that warning in `util.cu` makes sense (one that compares runtime
  version w/ driver version)
- [x] Remove cuda-all.h
- [ ] Look at `Scripts/Utils/mk-compile-commands.bash` and see whether we need
  to keep and why
  - [ ] Clean up dry-run targets in Makefile; we don't really need them.
  - [ ] If we keep it, annotate Makefiles to show why we need abspath

#### Simcommsys-utils

- [ ] Add option in simcommsys-utils masterslave executor to redirect stderr and
  stdout of workers somewhere, with a more sensible default.
- [ ] Finalizing the slurm_masterslave executor, which will allow us to run
  master-slave Simcommsys simulations as a SLURM array. Also write documentation
  for this in the wiki.
- [ ] simcommsys-utis warning when there are no matches in a group
- [ ] Testing, particularly of the functionality for running jobs

## Pre-blessed merge

- [x] To change history so that commits pre 29 April 2024 use student email,
  more recent use work email.
- [ ] Think of what to do with pyshared library
- [ ] Fix the floor min and floor max logic (maybe move to simcommsys-utils)

## Near future

- [ ] To think of how to setup dependency between simcommsys and
  simcommsys-utils (both ways)
- [x] To add capability of Makefile to specify CUDA compute capability used in
  build.
- [ ] Make other binaries use the boost pre-processor library
- [ ] Allow user to select which vars should converge in the Monte-carlo
  simulation

## Far future

- [ ] Revisit `resultsfile` object, moving initialization to constructor as this
  is now possible.
- [ ] Rethink interface of codec to use matrix of probability dists instead of
  vector of vectors.
- [ ] Refactor instrumented to use a list of objects (each with timing, name,
  and count) rather than separate lists

# Feature Requests

- [ ] Add support for specifying interface arithmethic type in `commsys` objects
- [ ] Add facility for puncturing/padding at the mapper interface
- [ ] Plot posterior PDF at given boundary locations
- [ ] Generalize BPMR model to work with TVB **[shelve for now]**
- [ ] Implement BPMR receiver side **[shelve for now]**
- [ ] Implement simulator to capture boundary pdf entropy **[shelve for now]**
- [ ] Implement simulator to capture symbol pdf entropy **[shelve for now]**
