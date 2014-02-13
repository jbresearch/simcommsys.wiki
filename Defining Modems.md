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


## Class Hierarchy

The `blockmodem` class defines an interface where a fixed-size block of
abstract symbols is represented by a same-size block of channel symbols.
Interfaces are provided for:
- modulation, or the transformation of a sequence of abstract symbols to a
same-length sequence of channel sybmols
- demodulation, or the determination of likelihoods of each possible
transmitted symbol at each block index, given a sequence of received channel
symbols

To support insertion/deletion channels, the demodulation interface allows
the sequences of transmitted and received channel symbols to have different
lengths.

General notes and recommendations for all classes:
- Documentation is only given for the latest canonical representation.
- A comment phrased as a question indicates a boolean flag.
- It is suggested that the math used is `double` generally.
- If there is any doubt with respect to math range problems, then use
`logrealfast` (without normalization should also be fine). This is
significantly slower (about 6x between `logrealfast` and `double` if memory
serves me right).

### Abstract Modem

This class defines a modem suitable for abstract channels, where each channel
symbol is taken from a finite alphabet.

1. *Identifier*: `direct_blockmodem<type,container,real>`, where:
   * `type` = `bool` | `gf2` | `gf4` ... (or `erasable<type>` for all these),
   is the channel symbol type
   * `container` = `vector` | `matrix`,
   is the shape of the input/output sequences
   * `real` = `float` | `double` | `logrealfast`,
   is the interface arithmetic type
1. This mapper requires no further parameters

### *M*-ary Phase Shift Keying

This class defines a *M*-ary Phase Shift Keying modulation, suitable for
signal-space channels.
Symbols are defined as equally-spaced points on the unit circle in
signal-space, mapped using a Gray code.

1. *Identifier*: `mpsk`
1. *Alphabet size*: the number of symbols to represent on the channel

### Quadrature Amplitude Modulation

This class defines Quadrature Amplitude Modulation, suitable for signal-space
channels.
Symbols are defined in a square constellation of unit-spaced points, symmetric
around the origin, and mapped using a Gray code.
Only square constellations of multi-binary symbols are supported.

1. *Identifier*: `qam`
1. *Alphabet size*: the number of symbols to represent on the channel; this
needs to be an even power of two (a power of two so that each symbol can
be represented by an integral number of bits, and even to allow a square
representation)
