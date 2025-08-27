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

## Assumptions

1. You have cloned and checked out the SimCommSys repository locally to
   `/path_to_simcommsys/` (c.f. [[Checking out the Source Code]]).
1. You have built and installed SimCommSys as explained in
   [[Building and Installing SimCommSys]]
1. You keep systems to be simulated and the corresponding simulation results
   in a local folder `/path_to_experiments/`, presumably as a git repository.
1. You have followed [[Setting up and Running a Simulation]] and ran a couple
   of simulations.
1. Your experiments directory contains the folder structure as described in the
   [[Setting up and Running a Simulation]], in particular you need to have
   a folder called `Figures`.


## Plotting the Graphs

1. Ensure you have the `plot_graphs.py` file in your
   `/path_to_experiments/YourSimulations/` folder.
1. Rename the script to give a more meaningful name that indicates what it
   plots (look at other simulation folders for inspiration).
1. Change the file to suit your needs. It should be fairly well-documented and
   self-explanatory but you might need to check the online Python documentation
   every now and then.
1. Once you have made your changes, save it.
1. Ensure that it is executable by your user - if not do a `chmod 755`
   on the file.
1. In the same directory as the file, execute it by calling
   `./nameOfYourPlotGraphs.py`

**Note:** The current process creates figures in the `Figures` folder but those
should be ignored by git and hence not checked in. The reason is that they
can be re-generated quickly and would simply take up too much space. Plots
intended for publication need to be copied to the appropriate folder containing
the details of the paper.


## Troubleshooting

1. If you get an error that indicates no module simcommsys can be found then
   your `PYTHONPATH` is not set properly. In this case:
   1. Do an `echo $PYTHONPATH` to check what it is set to and if it is set,
      ensure that it points to the correct directory.
   1. If it does then type `export PYTHONPATH` and try again.
1. Any other error is likely to be either in your code or your results file.
   - Make sure that your results file does not contain any spurious newlines:
      the descriptions of any of the components in your system must
      not return a description that includes `\n`
   - Coding errors are best investigated by looking at other plot files in
      other simulations and looking for differences.
