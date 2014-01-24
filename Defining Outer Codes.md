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

Codes for conventional substitution-error correction are mostly implemented
as a `codec_softout` object, which itself is derived as follows:

`codec_softout` → `codec`

The base class `codec` defines an interface where a fixed-size block of
message symbols is represented by a block of encoded symbols, where the
alphabet sizes are possibly different.
The decoder is initialized with soft input (probabilities of each possible
encoded symbol).
The `codec_softout` adds an initialization interface that can make use of
prior information, and a decoding interface that returns soft output.

General notes and recommendations for all classes:
- Documentation is only given for the latest canonical representation.
- A comment phrased as a question indicates a boolean flag.
- It is suggested that the math used is `double` generally.
- If there is any doubt with respect to math range problems, then use
`logrealfast` (without normalization should also be fine). This is
significantly slower (about 6x between `logrealfast` and `double` if memory
serves me right).

### Reed-Solomon

This class defines a Reed-Solomon code of length *n* and dimension *k* over a
*q*-ary finite field.  Note that *n* is either *q* or *q*-1 and 1 < *k* < *n*-1.
The Berlekamp algorithm is used to decode any received word.

1. *Identifier*: `reedsolomon<type>`, where:
   * `type` = `gf2` | `gf4` ..., is the channel symbol type and the size of
   the finite field
1. *n*: the length of the code
1. *k*: the code dimension
