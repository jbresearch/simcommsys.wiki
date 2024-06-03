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

**Author:** Aaron Abela

This document describes how to convert an AList format for LDPC codes to the serialized format required by SimCommSys on Linux.

## Assumptions

1. You know what are AList formats.
1. You know what is a Galois Field (GF).
1. You have installed all required software (c.f. [[Building and Installing SimCommSys]]).

## Converting an AList Format to Serialized Format over GF(2)

In this example we will show how to convert an AList format for a GF(2) LDPC code.

```
7 3
3 4
1 1 1 2 2 2 3
4 4 4
1 0 0
2 0 0
3 0 0
1 2 0
1 3 0
2 3 0
1 2 3
1 4 5 7
2 4 6 7
3 5 6 7
```
1. Copy an AList format for a GF(2) LDPC code that you want to convert. Above is an example of an AList format for the 3×7 parity-check matrix of the binary (7,4) Hamming Code:
1. Open a new Linux shell.
1. Run the following command in the Linux shell:  `testldpc.master-omp-mpi-gmp.release -s`
1. Copy and paste the AList format of step 1 to the Linux shell and press  `enter `.
1. The outputted serialized format is only the serialized part for the Codec part NOT the full serialized format required by SimCommSys. In the case you want some full examples, make sure to check the SimCommSys paper written by Professor Johann A. Briffa and Stephan Wesemeyer.
1. The respective seralized format for the chosen LDPC code should be printed in the terminal as shown in the below image.

![Example showing how to convert an AList format over GF(2) to Serialized Format](Figures/alisttoserialize-gf2.png)

## Converting an AList Format to Serialized Format overe Non-Binary GF

In this example we will show how to convert an AList format for a GF(64) LDPC code.

```
16 8 64
2 4
2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2
4 4 4 4 4 4 4 4
4 32   6 39
3 6   7 36
5 52   8 62
1 27   2 60
2 45   7 45
3 21   6 2
1 1   3 56
4 23   7 10
2 32   5 61
1 36   8 12
4 60   5 26
6 24   8 53
7 58   8 27
3 47   5 11
2 23   6 11
1 49   4 45
4 27   7 1   10 36   16 49
4 60   5 45   9 32   15 23
2 6   6 21   7 56   14 47
1 32   8 23   11 60   16 45
3 52   9 61   11 26   14 11
1 39   6 2   12 24   15 11
2 36   5 45   8 10   13 58
3 62   10 12   12 53   13 27
```
1. Copy an AList format for a GF(64) LDPC code that you want to convert. Above is another example of an AList format for a (N=16,K=8) LDPC code with Code Rate 0.5 over GF(64):
1. Open a new Linux shell.
1. Run the following command in the Linux shell:  `testldpc.master-omp-mpi-gmp.release -s -t gf64`
1. Copy and paste the AList format of step 1 to the Linux shell and press  `enter`.
1. The respective serialized format for the chosen non-binary LDPC code should be printed in the terminal as shown in the below image.

![Example showing how to convert an AList format over GF(64) to Serialized Format](Figures/alisttoserialize-gf64.png)

Some important points to consider:
1. For the `testldpc.master-omp-mpi-gmp.release` the `master-omp-mpi-gmp` part will vary according to the binaries you built. Make sure to change that accordingly.
1. The second example for non-binary LDPC codes applies to any non-binary Galios Fields. Just change the respective GF parameter accordingly e.g. for a GF(128) replace `gf64` with `gf128`
1. To see all the options available in the  `testldpc.master-omp-mpi-gmp.release` binary use the following command: `testldpc.master-omp-mpi-gmp.release --help`


