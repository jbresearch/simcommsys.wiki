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

## The communication system model

The figure below shows a simplified version of the communication
system model that is supported by our framework.

![The SimCommSys communication system model](Figures/CommSysFlowchart.png)

The codec block represents the code that is to be tested, and consists of
an encoder and its corresponding decoder.
In order to create a new code, the user simply needs to inherit from
the abstract class `codec` or, if the code can provide soft output,
`codec_softout`.
In turn this inherits from the `codec` class; it is provided for
convenience, and also allows iterative decoding between the codec and modems
that support this.

The remaining components are straightforward to explain.
After encoding the information with the encoder, it is the responsibility
of the mapper component to translate, if required, the output symbols of the
encoder to the symbols that can be modulated by the chosen modulation scheme.
For example, this translation is necessary when the code alphabet is over
*q*-ary alphabet with *q* = 2<sup>*k*</sup> for some *k*>1, and the channel
modulation scheme is binary.
The mapper can also be used to interleave the codec output and to puncture
it to increase the code rate.
Obviously, at the receiving end any interleaving or puncturing needs to be
undone and the received symbols need to be mapped back to the alphabet that
the codec understands.

The modem is responsible for translating the abstract symbols to their
equivalent channel representation.
A number of different modems are available, including commonly used
ones for channels with a signal-space representation.
These include *M*-ary phase-shift keying (PSK) with variable *M* (including
*M*=2 for BPSK, etc.) and quadrature amplitude modulation (QAM).
Null modems are also available for abstract channels.

Finally, the channel represents the medium over which the modulated signal
is transmitted and exposed to noise or corruption.
Again a number of channels are available, including the commonly used
additive white Gaussian noise (AWGN) channel.
Asbtract channels are also available, including the *q*-ary erasure channel,
*q*-ary symmetric channel, and also channels with insertion, deletion and
substitution errors.
In the case of such synchronization error channels, the length of the
transmitted sequence (i.e. entering the channel) might not be the same as
that of the received sequence.

A summary of the principal communication system components available
in the SimCommSys code base is given below, followed by a list of codec
sub-components.


**Table I:** Summary of the principal communication system components available in the code base.

| *Base*       | *Class*                                                                   | *Description*                                                                                                                                                                       |
| ------------ | ------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `codec`      | [`reedsolomon`](Defining-Outer-Codes#reed-solomon)                        | Reed-Solomon code over *q*-ary alphabet of length *n* ∈ {*q*,*q*-1} and dimension 1 < *k* < *n*-1 with Berlekamp decoder                                                            |
|              | [`ldpc`](Defining-Outer-Codes#ldpc)                                       | LDPC code over *q*-ary alphabet of length *n* and dimension *m*                                                                                                                     |
|              | [`mapcc`](Defining-Outer-Codes#map-decoded-convolutional-code)            | Convolutional code with BCJR decoder                                                                                                                                                |
|              | [`repacc`](Defining-Outer-Codes#repeat-accumulate)                        | Repeat-Accumulate code with BCJR decoder                                                                                                                                            |
|              | [`sysrepacc`](Defining-Outer-Codes#systematic-repeat-accumulate)          | Systematic Repeat-Accumulate code with BCJR decoder                                                                                                                                 |
|              | [`turbo`](Defining-Outer-Codes#turbo)                                     | Parallel concatenated convolutional code with variable interleavers and BCJR decoder                                                                                                |
|              | [`memoryless`](Defining-Outer-Codes#memoryless)                           | Simple mapping, with or without repetition                                                                                                                                          |
|              | [`uncoded`](Defining-Outer-Codes#uncoded)                                 | Uncoded transmission (output is copy of input)                                                                                                                                      |
|              | [`codec_multiblock`](Defining-Outer-Codes#multi-block)                    | Meta-codec that concatenates a number of blocks of the underlying codec (for interleaving across blocks)                                                                            |
|              | [`codec_concatenated`](Defining-Outer-Codes#concatenated)                 | Meta-codec that concatenates a sequence of codecs (with intermediate mappers)                                                                                                       |
| `blockmodem` | [`dminner`](Defining-Inner-Codes#dminner)                                 | Sparse inner codes with distributed marker sequence and Davey-MacKay decoder                                                                                                        |
|              | [`marker`](Defining-Inner-Codes#marker)                                   | Marker codes with bit-level MAP decoder (Ratzer)                                                                                                                                    |
|              | [`tvb`](Defining-Inner-Codes#tvb)                                         | Time-Varying Block codes with GPU-enabled symbol-level MAP decoder                                                                                                                  |
| `mapper`     | [`map_straight`](Defining-Mappers#straight-mapper)                        | Each modulation symbol encodes exactly one encoder symbol                                                                                                                           |
|              | [`map_interleaved`](Defining-Mappers#interleaved-mapper)                  | Random interleaving of symbols within the block                                                                                                                                     |
|              | [`map_permuted`](Defining-Mappers#permuted-mapper)                        | Random permutation of symbols at each index                                                                                                                                         |
|              | [`map_aggregating`](Defining-Mappers#aggregating-mapper)                  | Each modulation symbol encodes more than one encoder symbol (e.g. binary codecs on *q*-ary modems)                                                                                  |
|              | [`map_dividing`](Defining-Mappers#dividing-mapper)                        | Each encoder symbol is represented by more than one modulation symbol (e.g. *q*-ary codecs on binary modems)                                                                        |
|              | [`map_stipple`](Defining-Mappers#stipple-mapper)                          | Punctured mapper for turbo codes, with all information symbols transmitted and parity symbols taken from successive sets; equivalent to odd/even puncturing for two-set turbo codes |
|              | [`map_concatenated`](Defining-Mappers#concatenated-mapper)                | Meta-mapper that concatenates a sequence of mappers                                                                                                                                 |
| `blockmodem` | [`direct_blockmodem`](Defining-Modems#abstract-modem)                     | Abstract *q*-ary channel modulation                                                                                                                                                 |
|              | [`mpsk`](Defining-Modems#m-ary-phase-shift-keying)                        | *M*-ary Phase Shift Keying modulation with Gray code mapping of adjacent symbols in constellation                                                                                   |
|              | [`qam`](Defining-Modems#quadrature-amplitude-modulation)                  | Quadrature Amplitude Modulation for square constellations with Gray code mapping of adjacent symbols                                                                                |
| `channel`    | [`awgn`](Defining-Channels#additive-white-gaussian-noise)                 | Additive White Gaussian Noise channel (for signal-space modulations)                                                                                                                |
|              | [`laplacian`](Defining-Channels#additive-laplacian-noise)                 | Additive Laplacian Noise channel (for signal-space modulations)                                                                                                                     |
|              | [`qec`](Defining-Channels#q-ary-erasure-channel)                          | *q*-ary erasure channel (for abstract modulations)                                                                                                                                  |
|              | [`qsc`](Defining-Channels#q-ary-symmetric-channel)                        | *q*-ary symmetric substitution channel (for abstract modulations)                                                                                                                   |
|              | [`qids`](Defining-Channels#q-ary-insertion-deletion-substitution-channel) | *q*-ary insertion, deletion, and substitution channel (for abstract modulations)                                                                                                    |
|              | [`bpmr`](Defining-Channels#bit-patterned-media-recording)                 | Bit-Patterned Media Recording channel of Iyengar, Siegel and Wolf, 2011                                                                                                             |

**Note:** The encoders/decoders for insertion/deletion correcting codes are
implemented using the `blockmodem` interface due to the required access to
the `channel`, which is only available through the `blockmodem` interface.


**Table II:** Summary of available codec sub-components.

| *Base*        | *Class*       | *Description*                                                                                                                 |
| ------------- | ------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `fsm`         | `dvbcrsc`     | Circular recursive systematic convolutional code from the DVB standard                                                        |
|               | `gnrcc`       | Non-recursive convolutional code over *q*-ary alphabet with encoder polynomials expressed in controller-canonical form        |
|               | `grscc`       | Recursive systematic convolutional code over *q*-ary alphabet with encoder polynomials expressed in controller-canonical form |
|               | `nrcc`        | Binary non-recursive convolutional code with encoder polynomials expressed in controller-canonical form                       |
|               | `rscc`        | Binary recursive systematic convolutional code with encoder polynomials expressed in controller-canonical form                |
|               | `zsm`         | A zero-state machine, or in other words a repeater                                                                            |
|               | `cached_fsm`  | Meta-fsm that pre-computes and caches the input/output table of its component `fsm`                                           |
| `interleaver` | `flat`        | Null interleaver (usually used for the first parity sequence)                                                                 |
|               | `berrou`      | The original turbo code interleaver of Berrou *et al.*, 1993                                                                  |
|               | `helical`     | Helical interleaver                                                                                                           |
|               | `rectangular` | Simple rectangular interleaver                                                                                                |
|               | `shift_lut`   | Circular-shifting interleaver                                                                                                 |
|               | `named_lut`   | A general interleaver specified as a look-up table (generated externally)                                                     |
|               | `uniform_lut` | Random interleaver (with uniform distribution)                                                                                |
|               | `rand_lut`    | Random interleaver with simile property                                                                                       |
|               | `onetimepad`  | Interleaver that performs symbol-by-symbol modular addition between input and a random sequence                               |
|               | `padded`      | Meta-interleaver that concatenates any interleaver with a `onetimepad`                                                        |

**Note:** The `fsm` class implements a finite state machine interface, which
is used to specify the encoder in a convolutional code.  This is needed
for obvious reasons in the `mapcc` and `turbo` classes; it is also used to
specify the accumulator in `repacc` and the mapping in `memoryless`.

**Note:** The `interleaver` class implements the interface for the interleaver
used in parallel concatenated convolutional codes, creating diversity between
the parity sequences.

## The Monte Carlo simulator model

In addition to the ease of setting up different combinations of codecs,
mappers, modems and channels, the framework also provides a feature-rich
simulator.
This can be configured to gather numerous performance measurements of the
described system, including symbol error rate (SER), frame error rate (FER),
and the timings of various components.

An overview of the simulator model implemented by our framework is
shown in the figure below, where the communication system is
considered as a block box that performs the complete cycle of events of
the communication system model.

![The SimCommSys simulator model](Figures/SimulatorFlowchart.png)

In SimCommSys, the simulator object defines the input sequences to be cycled
through the communication system object; a results collector component
compares the input and output of the communication system and computes the
required statistics.
This modular architecture allows the user to simulate any given communication
system under different input conditions and to collect a range of possible
results.
The simulator object implements a substantial part of the experiment interface,
that concerned with computing a single sample.
The accumulation of aggregate statistics from multiple samples is typically
performed by the binomial experiment object; this is suitable for error-rate
experiments, which can be seen as Bernoulli trials.
Finally, the Monte Carlo object implements the necessary loops to obtain
enough samples until convergence is achieved.
%
A summary of classes providing simulation types and related facilities
(such as results collectors) can be found below.

**Table III:** Summary of classes providing simulation types and related facilities (such as results collectors).

| *Base*                | *Class*                    | *Description*                                                                                                                                                                                                     |
| --------------------- | -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `experiment_binomial` | `commsys_simulator`        | Generic simulator of communication systems, supporting random, all-zero, or user-specified input sequences, and a modular results collection interface; simulation parameter specifies channel conditions         |
|                       | `commsys_stream_simulator` | Variation on `commsys_simulator` that simulates stream transmission and reception, where the start and end of each frame are not assumed to be known *a priori* and are instead estimated by the receiver         |
|                       | `commsys_threshold`        | Variation on `commsys_simulator` where the simulation parameter specifies the modem threshold setting; the channel conditions are fixed to a value specified in this object                                       |
| `experiment_normal`   | `commsys_timer`            | Meta-experiment to determine timings of individual components of a given communication system                                                                                                                     |
| results collector     | `errors_hamming`           | Conventional symbol and frame error rates (SER, FER) computed using the Hamming distance metric                                                                                                                   |
|                       | `errors_levenshtein`       | As for `errors_hamming`, with additional symbol error rate computed using the Levenshtein metric                                                                                                                  |
|                       | `fidelity_pos`             | Computation of the fidelity metric at frame and codeword boundary positions, for synchronization error correcting codes                                                                                           |
|                       | `hist_symerr`              | Computes histogram of symbol error count for each block simulated                                                                                                                                                 |
|                       | `prof_burst`               | Determines the error probabilities for the first symbol in a frame, a symbol following a correctly-decoded one. and a symbol following an incorrectly-decoded one; used to determine the error burstiness profile |
|                       | `prof_pos`                 | Computes symbol-error histogram as dependent on position within block                                                                                                                                             |
|                       | `prof_sym`                 | Computes symbol-error histogram as dependent on source symbol value                                                                                                                                               |

**Note:** `experiment_binomial` implements the interface for an experiment
where a binomial proportion is estimated, approximating the error with a
normal distribution.

**Note:** `experiment_normal` implements the interface for an experiment
where the samples take a normal distribution, and the mean of the distribution
needs to be estimated.

**Note:** While there is no base class for results collectors, the interface
is specified in `commsys_simulator`, where objects of this type are used to
specify the results to be collected in a given simulation.

## Local or distributed simulation

The simulator (through the Monte Carlo object) is designed to work in a
distributed setup using a client-server model, but can also work as a single
local process.
The latter mode is useful, for example, for quick simulations or when
gathering timings for benchmarking and optimization.

<!-- Explain distributed model -->

In client-server mode, a server process controls the simulation and is
responsible for gathering all the results.
When starting a distributed simulation, the user specifies the port the
server listens on.
The user also passes a text-based configuration file that specifies the details
of the components needed in the simulation.
The user can then start any number of client processes either on the same
machine or across any number of networked computers.
The clients communicate with the server process using TCP/IP socket connections
to the specified port.
The server process keeps track of the number of clients and can accept new
ones at any time.
Additionally, if a client process dies or is otherwise disconnected, the
server removes it from the list of connections and is otherwise unaffected.
Together, these allow the user to dynamically scale the resources allocated
to a particular simulation.
Once the server process has finished the simulation, it will cleanly terminate
all the clients before stopping.
Should the server process stop inadvertently, for example if the user
switched off the machine running the server process, all clients terminate
automatically when their connection with the server process is lost.
This behaviour prevents the client processes from using up resources on the
client machines unnecessarily.
The figure below illustrates this principle.

![The SimCommSys client-server model](Figures/ClientServer.png)

Note that in the distributed case, timings are only useful provided all the
client machines are homogeneous both in hardware and software.

<!-- Explain required simulation parameters (range and convergence) -->

When starting a simulation, the user also specifies the range of channel
conditions to be simulated and the convergence requirements for the simulation.
The channel conditions are usually specified in terms of the signal-to-noise
ratio (SNR) or error probabilities, with the range specified by the initial
and final values and a step factor.
Depending on the requirements of the channel used, the user can specify whether
the step factor is applied additively (e.g. in the case of the AWGN channel)
or multiplicatively (e.g. for abstract channels like insertion-deletion or
erasure channels).
Convergence requirements may be specified as the number of error events to
be accumulated (conventionally 100) or by specifying the required confidence
interval (as an error margin together with a confidence value).
When a confidence interval is set, the simulation is considered to have
converged when the true value is within the error margin of the current
estimate, at the stated confidence level.

<!-- Explain client process and results collection -->

Once the server process is up, all that any client process requires is
the hostname or IP address of the server process and the port number it is
listing on.
On connection, the server sends the system configuration to the client together
with the channel parameter to simulate.
Each client seeds its random generator with a true random value from the OS.
This ensures that all clients simulate different random input sequences, noise
patterns, and (for applicable systems) different random system components
(e.g. random interleavers).
The client instantiates all the necessary components and runs the simulation
sending results back to the server process regularly.
The server process aggregates results from all clients, and stores these
in a human-readable text file.
Intermediate results (i.e. aggregate results that have not yet converged)
are stored regularly on file, with the full state of the simulation.
This allows the server to continue a previously terminated simulation, and
mitigates the risk of server failure on long-running simulations.
The code base provides a python module and a simple script which can be
easily modified to present the results graphically using the
[matplotlib library](http://matplotlib.org/).
