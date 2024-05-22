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

The `mapper` class defines an interface where a fixed-size block of encoded
symbols is represented by a fixed-size block of modulation symbols, where
the block lengths and alphabet sizes are possibly different.
Interfaces are provided for the transformation of:
- `codec` output sequence to a `blockmodem` input sequence
- received symbol probabilities from the `blockmodem` to the required block
and alphabet size for use by the `codec`
- the (extrinsic) probabilities from `codec_softout` output to the required
block and alphabet size for use as `blockmodem` input priors.

General notes and recommendations for all classes:
- Documentation is only given for the latest canonical representation.
- A comment phrased as a question indicates a boolean flag.
- It is suggested that the math used is `double` generally.
- If there is any doubt with respect to math range problems, then use
`logrealfast` (without normalization should also be fine). This is
significantly slower (about 6x between `logrealfast` and `double` if memory
serves me right).

### Straight Mapper

This class defines a straight symbol mapper; this is a rate-1 mapper for
cases where each modulation symbol encodes exactly one encoder symbol.

1. *Identifier*: `map_straight<container,real>`, where:
   * `container` = `vector` | `matrix`,
   is the shape of the input/output sequences
   * `real` = `float` | `double` | `logrealfast`,
   is the interface arithmetic type
1. This mapper requires no further parameters

### Interleaved Mapper

This class defines a random interleaving symbol mapper; this is a rate-1 mapper
where each modulation symbol encodes exactly one encoder symbol.
The sequence of modulation symbols is a random permutation of the sequence
of encoder symbols, where the permutation is different for every frame.

1. *Identifier*: `map_interleaved<container,real>`, where:
   * `container` = `vector`,
   is the shape of the input/output sequences
   * `real` = `float` | `double` | `logrealfast`,
   is the interface arithmetic type
1. This mapper requires no further parameters

### Permuted Mapper

This class defines a random symbol-permuting mapper; this is a rate-1 mapper
where each modulation symbol encodes exactly one encoder symbol.
That is, the modulation symbol at index *i* is mapped to the encoder symbol at
index *i* with a random mapping that is different for every *i* and changes
for every frame.

1. *Identifier*: `map_permuted<container,real>`, where:
   * `container` = `vector`,
   is the shape of the input/output sequences
   * `real` = `float` | `double` | `logrealfast`,
   is the interface arithmetic type
1. This mapper requires no further parameters

### Aggregating Mapper

This class defines an aggregating symbol mapper; this is a rate-1 mapper
for cases where each modulation symbol encodes more than one encoder symbol.
For example, it will allow the use of binary codecs on *q*-ary modulators.

1. *Identifier*: `map_aggregating<container,real1,real2>`, where:
   * `container` = `vector`,
   is the shape of the input/output sequences
   * `real1` = `float` | `double` | `logrealfast`,
   is the interface arithmetic type
   * `real2` = `float` | `double` | `logrealfast`,
   is the internal arithmetic type
1. This mapper requires no further parameters

### Dividing Mapper

This class defines a dividing symbol mapper; this is a rate-1 mapper for
cases where each encoder symbol is represented by more than one modulation
symbol.
For example, it will allow the use of *q*-ary codecs on binary modulators.

1. *Identifier*: `map_dividing<container,real1,real2>`, where:
   * `container` = `vector`,
   is the shape of the input/output sequences
   * `real1` = `float` | `double` | `logrealfast`,
   is the interface arithmetic type
   * `real2` = `float` | `double` | `logrealfast`,
   is the internal arithmetic type
1. This mapper requires no further parameters

### Stipple Mapper

This class defines a punctured mapper suitable for turbo codes, where all
information symbols are transmitted, and parity symbols are taken from
successive sets.
This results in an overall rate of 1/2; for a two-set turbo code, this
corresponds to odd/even puncturing.

1. *Identifier*: `map_stipple<container,real>`, where:
   * `container` = `vector`,
   is the shape of the input/output sequences
   * `real` = `float` | `double` | `logrealfast`,
   is the interface arithmetic type
1. *Stride*: the number of parity sequences from which to successively take
one (generally equal to the number of turbo code parallel sets)

### Concatenated Mapper

This class defines a meta-mapper that concatenates a sequence of mappers.

1. *Identifier*: `map_concatenated<container,real>`, where:
   * `container` = `vector`,
   is the shape of the input/output sequences
   * `real` = `float` | `double` | `logrealfast`,
   is the interface arithmetic type
1. *Version*: currently 1
1. *Number of concatenated mappers*: the number of `mapper` objects to
concatenate; a value of 1 is allowed, representing the degenerate case.
1. *Underlying mappers*: a sequence of `mapper` objects, to be applied in the
sequence presented. Each mapper except the last in the sequence is followed by:
   - *Interface size*: an integer specifying the alphabet size at the interface
   between this mapper and the next in the sequence
