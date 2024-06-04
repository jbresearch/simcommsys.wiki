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

This document describes how to convert an alist format for LDPC codes to the serialised format required by SimCommSys on Linux.

## Assumptions

1. You know what are alist formats.
1. You know what is a Galois Field (GF).
1. You have installed all required software as instructed: (c.f. [Building and Installing SimCommSys](https://dsrg-ict.research.um.edu.mt/jabriffa/simcommsys/-/wikis/Building-and-Installing-SimCommSys)).

## Converting an Alist Format to Serialised Format for an LDPC Code over GF(2)

In this example we will show how to convert an alist format for an LDPC code over GF(2) (binary LDPC code).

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
1. Copy the alist format for the binary LDPC code that you want to convert. Above is an example of an alist format for the 3×7 parity-check matrix of the binary (7,4) Hamming Code:
1. Open a new Linux terminal.
1. Run the following command in the Linux terminal:  `testldpc.master-omp-mpi-gmp.release -s`
1. Copy and paste the above alist to the Linux terminal and press `enter`.
1. Note that the outputted serialised format is only the serialised part for the Codec part not the full serialised format required by SimCommSys. In the case you require full examples, make sure to check the SimCommSys paper written by Professor Johann A. Briffa and Stephan Wesemeyer.
1. The respective serialised format for the chosen LDPC code should be printed in the terminal as shown in the below image.

![Example showing how to convert an alist format for an LDPC code over GF(2) to serialised format as required by SimCommSys.](Figures/alisttoserialize-gf2.png)

## Converting an Alist Format to Serialised Format for a Non-Binary LDPC over GF(q>2)

In this example we will show how to convert an alist format for an LDPC code over GF(64).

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
1. Copy an alist format for an LDPC code over GF(64) that you want to convert. Above is another example of an alist format for a (N=16,K=8) LDPC code with Code Rate 0.5 over GF(64):
1. Open a new Linux terminal.
1. Run the following command in the Linux terminal:  `testldpc.master-omp-mpi-gmp.release -s -t gf64`
1. Copy and paste the above alist to the Linux terminal and press `enter`.
1. The respective serialised format for the chosen non-binary LDPC code should be printed in the terminal as shown in the below image.

![Example showing how to convert an alist format of an LDPC code over GF(64) to serialised format as required by SimCommSys.](Figures/alisttoserialize-gf64.png)

Some important points to consider:
1. For the `testldpc.master-omp-mpi-gmp.release`, the `master-omp-mpi-gmp` part will vary according to the binaries you built. Make sure to change that accordingly.
1. The second example for non-binary LDPC codes applies to any non-binary Galios Fields. Just change the respective GF parameter accordingly e.g. for an LDPC code over GF(128) replace `gf64` with `gf128`
1. To see all the options available in the  `testldpc.master-omp-mpi-gmp.release` binary use the following command: `testldpc.master-omp-mpi-gmp.release --help`


