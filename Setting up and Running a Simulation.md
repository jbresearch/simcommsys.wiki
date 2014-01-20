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

**Author:** Stephan Wesemeyer

**TODO:** Update instructions according to current scripts.

**TODO:** Move necessary scripts, libraries, and templates into the simcommsys
folder and update the documentation accordingly.


## Assumptions

1. You have cloned and checked out the SimCommSys repository locally to
   `/path_to_simcommsys/`.
1. You have built and installed SimCommSys as explained in
   [[Building and Installing SimCommSys]]
1. You keep systems to be simulated and the corresponding simulation results
   in a local folder `/path_to_experiments/`, presumably as a git repository.


## Set Up The Simulation

1. Change directory to `/path_to_experiments/`
1. Set up a new directory for your new set of simulations (`NewSimulations`)
   by copying the provided template in
   `/path_to_simcommsys/Examples/TemplateFolder`, for example:
```
cp -r /path_to_simcommsys/Examples/TemplateFolder NewSimulations
```
1. Change directory to `NewSimulations`.
1. Copy the systems that you want to simulate into the `Systems` folder (either
   using `git cp` if they are under version control or just `cp` and `git add`
   if they are not).
1. Run `make` to ensure all the appropriate simulator files are created from
   the system files.
1. Commit your files to git.


## Running the simulation locally

This section shows you how to run a simulation in client-server mode on a
single machine.

1. Change directory to `/path_to_experiments/NewSimulations`
1. run the following command to generate data points for a logarithmic scale
```
simcommsys-batch.sh <tag> <port> <other> [<systems>]
<systems> is a list of systems to simulate in parallel
Simulations are run in screen processes named <port.system>
```
   where:
   - `<tag>` is the build tag name (XX in simcommsys.XX.release)
   - `<port>` is the first port on which the server should listen, or 'local'.
   If multiple systems are to be simulated, this is the first port used; this
   value is decremented for each subsequent system.
   - `<other>` contains any other parameters to pass to simcommsys, defining
   the simulation parameters.
   Typically this will include, at least:
      - `--start arg` is the channel parameter from which the simulation
      should start (e.g. SNR in dB or insertion/deletion probability)
      - `--stop arg` is the final channel parameter at which the simulation will finish
      (unless the result floor value has been reach previously)
   and
      - `--step arg` is the value which the simulator will add to obtain
      the channel parameter for the next simulation point
   or
      - `--mul arg` is the value which the simulator will multiply to
      the channel parameter to obtain the channel parameter for the next
      simulation point
   A number of other parameters have some default values or action and hence
   can be omitted if the default is correct. These include:
      - `--floor-min arg` specifies a threshold so that the simulation is
      stopped when at least one result converges below this value
      - `--floor-max arg` specifies a threshold so that the simulation is
      stopped when all results converges below this value
      - `--confidence arg` is the confidence level for computing margin of
      error (e.g. 0.90 for 90%)
      - `--relative-error arg` is the target error margin, as a fraction of
      result mean (e.g. 0.15 for ±15%)
   To obtain a complete list of supported parameters and their default values,
   run `simcommsys.master.release --help`.
   Note that the confidence and relative error parameters determine how long
   the monte carlo simulation is going to run.
   The lower the relative error and the higher the required confidence level
   is set the longer the simulation will need to run to achieve that.
   In order to obtain results that are publishable, it is recommended
   that these values should be set to a relative error of 0.05 (i.e. the
   true result will be within ±5% of the measured result) and a confidence
   interval of 0.99 (i.e. we are 99% certain that the true result lies within
   the specified relative error interval).
   For these values, if the measured result is 1 then we are 99% confident
   that the true result is between 0.95 and 1.05.
   For quick and dirty results and hence quicker results which are still
   indicative the default values are acceptable.
   - `<systems>` is a list of systems to simulate (started concurrently).
   Each system is specified by providing the absolute of relative path to the
   simulator file - typically these would be in the directory `Simulators`.
1. You can now start as many client process as you have CPUs by executing:
```
simcommsys.<tag>.release -e localhost:<port>
```
   where:
   - `<tag>` is the build tag name (XX in simcommsys.XX.release)
   - `<port>` is the port number you specified in the previous step.

Note that, when started with `simcommsys-batch.sh` the simulator server runs
in a screen session.
Use
```
screen -ls
```
to check that a session is running and
```
screen -r <id>
```
(where `<id>` is the screen session) to check it is running.


## Running the simulation on a cluster/grid

SimCommSys supports running simulations on a cluster (or multiple clusters) by
running simulation clients on cluster compute nodes.
The only constraint is that the machine where the simulation server is running
needs to be reachable from the cluster compute nodes on the TCP port where
the server process is listening.
Otherwise the principles are the same as for the local simulation.
SimCommSys comes with scripts to facilitate submitting simulation clients
on a number of cluster and grid middleware systems.

### Sun Grid Engine (SGE)

**System:** These scripts were developed for the Albert supercomputing
cluster at the University of Malta.

**TODO:** This section still to be written.

### Torque

**System:** These scripts were developed for the FEPS CUDA cluster in the
Faculty of Engineering and Physical Sciences, University of Surrey.

**TODO:** This section still to be written.

### EGEE (Enabling Grids for E-sciencE)

**System:** These scripts were developed for the European EGEE project.

**TODO:** The EGEE project officially ended, and the use of these scripts
is deprecated; this section to be updated when an alternative grid system
is identified and the scripts updated.

### Condor

**System:** These scripts were developed for the Tempest cluster in the
Department of Computing, University of Surrey.

**TODO:** Use of the tempest cluster is deprecated; this section to be updated
when an alternative Condor system is identified and the scripts updated.

The current convention is to run the server process on Hawker05 and the
client processes on the cluster, through the job scheduler.
If there are multiple people running simulations you need to ensure that every
one is allocated a unique range of ports, e.g.
   - jab: 9999 - 9900
   - swe: 9899 - 9800
   - hgs: 9799 - 9700

Note that Hawker05 is i686 and the cluster is x86_64, so the source code needs
to be compiled & installed both on hawker05 and tempest101. As hawker05 and
tempest101 share the same home directories so everything that is available to
hawker05 is available to tempest101. Unfortunately, tempest101 does not have an
svn client, so any checkouts/commits need to be done on hawker05.

However, if you have another Linux desktop on the internal network, you share
the same home directory with hawker05 and tempest101. If you have done any
checkouts on your desktop machine, the likelihood is that your svn client is
more recent than the one used on hawker05. This might mean that hawker05 will
refuse to checkout files as the svn metadata was generated by a newer version of
the svn client. If this is the case, you can either use separate working folders
or just ensure that you only ever check code out on your desktop machine.

1. The server process on hawker is started exactly as before. Please ensure that
   you use the right port ranges allocated to you.
1. To start the clients on the cluster you need to ssh onto tempest101 which is
   the designated headnode of the cluster.
1. Ensure that you have the lastest binaries for tempest by executing make
   install on tempest.
1. You can now simply execute:
```
submit-simcommsys.sh <tag> <count> <host> <first port> [<last port>]
```
   where:
   - `<tag>` should be something like stable-99 and refers to the appropriate
      release but might just be your branch name, e.g. jab
   - `<count>` is the number of processes you wish to start
   - `<host>` this is the host where the  server process is located, usually hawker05
   - `<first port>` is the first port on which the server process is listening
   - `<last port>` is the last port on which the server process is listening (note
      that `<first port>` must be less than `<last port>`)
   .
   So if you started a number of different server processes on hawker05
   which listen on consecutive ports in ascending order you can allocated
   the same number of clients to each of them with the above command.
   Most users will probably want to vary the number of clients per server
   process and hence will call submit-simcommsys.sh multiple times.

There are several commands that are useful to query/control the cluster:

1. `condor_status` gives an overview of how many CPUs the cluster has and whether
   they have been allocated to run any jobs
1. `condor_q` shows the current queues of jobs running on the cluster
1. `condor_rm <user>` removes all jobs owned by `<user>`
1. `condor_rm <condor.proc>` removes the given job
