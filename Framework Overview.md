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

The most important classes in this project are:
- libcomm::montecarlo, which implements a distributed Monte Carlo simulator.
   The simulator automatically detects convergence and terminates according
   to the required confidence and tolerance level.
- libcomm::commsys_simulator, which implements a libcomm::experiment as
   required by libcomm::montecarlo for simulating the performance of a
   complete communication system.
- libcomm::commsys, which defines a complete block-based communication
   system, including:
   - libcomm::codec, the error-control codec
   - libcomm::mapper, a symbol-mapping between the codec and modulator
   - libcomm::blockmodem, the modulation scheme
   - libcomm::channel, a model for the communications channel

\image html CommSysFlowchart.png "Data Flow in CommSys"
\image latex CommSysFlowchart.pdf "Data Flow in CommSys" width=\textwidth

A ToDo list for the project is kept at \ref todo.
