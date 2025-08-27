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

Codes for conventional substitution-error correction are mostly implemented as a
`codec_softout` object, which itself is derived as follows:

`codec_softout` → `codec`

The base class `codec` defines an interface where a fixed-size block of message
symbols is represented by a block of encoded symbols, where the alphabet sizes
are possibly different. The decoder is initialized with soft input
(probabilities of each possible encoded symbol). The `codec_softout` adds an
initialization interface that can make use of prior information, and a decoding
interface that returns soft output.

General notes and recommendations for all classes:
- Documentation is only given for the latest canonical representation.
- A comment phrased as a question indicates a boolean flag.
- It is suggested that the math used is `double` generally.
- If there is any doubt with respect to math range problems, then use
`logrealfast` (without normalization should also be fine). This is significantly
slower (about 6x between `logrealfast` and `double` if memory serves me right).

### Reed-Solomon

This class defines a Reed-Solomon code of length *n* and dimension *k* over a
*q*-ary finite field.  Note that *n* is either *q* or *q*-1 and 1 < *k* < *n*-1.
The Berlekamp algorithm is used to decode any received word.

1. *Identifier*: `reedsolomon<type>`, where:
   * `type` = `gf2` | `gf4` ..., is the channel symbol type and the size of
   the finite field
1. *n*: the length of the code
1. *k*: the code dimension

### LDPC

This class defines a LDPC code over *q*-ary alphabet of length *n* and dimension
*m*.

1. *Identifier*: `ldpc<type,real>`, where:
   * `type` = `gf2` | `gf4` ..., is the channel symbol type and the size of
   the finite field
   * `real` = `double` | `logrealfast` | `mpreal`, is the internal arithmetic
   type
1. *Version*: currently 5
1. *SPA type*: `trad` | `gdl`, is the sum-product algorithm implementation:
   * `trad` is computationally expensive but easy to understand
   * `gdl` uses Fast Hadamard/Fourier Transforms to speed up the computations
1. *Number of iterations*: the maximum number of iterations for the algorithm
   [normally 100]
1. *Clipping method*: method of avoiding probs of zero:
   * `zero` is where all probabilities of zero are replaced with `almostzero`
   * `clip` is where all probabilities less than `almostzero` are replaced with
     `almostzero`
1. *Reduce generator matrix to REF?*: flag to indicate whether to reduce the
   generator matrix to row-echelon form (guarantees systematic output).
1. *Length (n)*: the length of the code
1. *Dimension (m)*: the dimension of the parity check matrix
1. *Max column weight*: the maxiumum number of non-zero entries per column
1. *Max row weight*: the maximum number of non-zero entries per row
1. *Non-zero values*: indicates how the non-zero values are to be determined:
   * `ones` sets all entries to 1. This is usual in the binary case, where there
   is no point in writing the values as they will be 1 anyway. This setting
   requires no further parameters.
   * `random` generates non-zero entries randomly. This must be followed by:
      1. *Seed*: an unsigned 32-bit integer which contains the seed for the
      random number generator
   * `provided` reads the values from the file
1. *Column weight vector*:
   * the number of columns, followed by
   * a space-separated list of the number of non-zero entries for each column
1. *Row weight vector*:
   * the number of rows, followed by
   * a space-separated list of the number of non-zero entries for each row
1. *Non zero positions per col*: specified as a sequence of vectors, one for
   each column, where each vector is serialized as:
   * the number of elements
   * a space-separated list of elements, each identifying the row index
1. *Non zero values per col*: (only if non-zero values are `provided`) specified
   as a sequence of vectors, one for each column, where each vector is
   serialized as:
   * the number of elements
   * a space-separated list of elements, each identifying the row value. Each
     element/row value must be in binary format. E.g. the element/row value (in
     decimal) 32 has to be represented as 1000.

### MAP-decoded Convolutional Code

This class defines a fixed-length convolutional code with BCJR decoder.

1. **Identifier**: `mapcc<real1,real2>`, where:
   - `real1` = `float` | `double` | `mpreal` | `mpgnu` | `logreal` |
     `logrealfast`,
     is the internal arithmetic type
   - `real2` = `float` | `double` | `logrealfast`,
     is the interface arithmetic type
2. **Encoder**: the finite state machine object defining the encoder (c.f.
   [Defining Encoders](#))
3. **Message length (including tail, if any)**: input sequence length in
   timesteps (including tail, if any). Note that if the encoder has more than
   one input line, the actual message length will be a multiple of this value.
4. **Terminated?**: flag indicating the trellis will be terminated; the length
   of the tail depends on the number of states in the encoder.
5. **Circular?**: flag indicating that tail-biting is used, for a circular
   trellis (i.e. the start and end state of the trellis are guaranteed to be the
   same state at the encoder).


### Repeat-Accumulate

This class defines a repeat-accumulate code with BCJR decoder.

1. *Identifier*: `repacc<real1,real2>`, where:
   * `real1` = `float` | `double` | `mpreal` | `mpgnu` | `logreal` |
     `logrealfast`,
   is the internal arithmetic type
   * `real2` = `float` | `double` | `logrealfast`,
   is the interface arithmetic type
1. *Version*: currently 3
1. *Repetition codec*: the [`memoryless`](#wiki-memoryless) object defining the
repetition code; note that this allows any simple mapping.
1. *Accumulator*: the finite state machine object defining the accumulator (c.f.
[[Defining Encoders]])
1. *Interleaver*: the interleaver object between repeater and accumulator (c.f.
[[Defining Interleavers]])
1. *Number of iterations*: the number of iterations for the algorithm
1. *Terminated?*: flag indicating the trellis will be terminated; the length of
the tail depends on the number of states in the accumulator.
1. *Lower clipping threshold*: any probabilities below this value will be
replaced by this value.

### Systematic Repeat-Accumulate

This class defines a systematic repeat-accumulate code with BCJR decoder.

1. *Identifier*: `sysrepacc<real1,real2>`, where:
   * `real1` = `float` | `double` | `mpreal` | `mpgnu` | `logreal` |
     `logrealfast`,
   is the internal arithmetic type
   * `real2` = `float` | `double` | `logrealfast`,
   is the interface arithmetic type
1. Remaining entries are the same as for [`repacc`](#wiki-repeat-accumulate).

### Turbo

This class defines a parallel concatenated convolutional code with variable
interleavers and BCJR decoder.

1. *Identifier*: `turbo<real1,real2>`, where:
   * `real1` = `float` | `double` | `mpreal` | `mpgnu` | `logreal` |
     `logrealfast`,
   is the internal arithmetic type
   * `real2` = `float` | `double` | `logrealfast`,
   is the interface arithmetic type
1. *Version*: currently 2
1. *Encoder*: the finite state machine object defining the parity encoder (c.f.
[[Defining Encoders]])
1. *Number of parallel sets*: total number of parallel concatenations
1. *Interleavers*: a sequence of interleavers, one for each parallel encoding
(c.f. [[Defining Interleavers]])
1. *Terminated?*: flag indicating the trellis will be terminated; the length of
the tail depends on the number of states in the encoder.
1. *Circular?*: flag indicating that tail-biting is used, for a circular trellis
(i.e. the start and end state of the trellis are guaranteed to be the same at
the encoder).
1. *Parallel decoder?*: flag indicating that the parallel encodings are decoded
in parallel, taking as prior input the combined extrinsic information from all
other encodings. For a turbo code with two parallel encodings, this is
equivalent to serial decoding.
1. *Number of iterations*: the number of decoding iterations to perform (this is
a fixed value).

### Memoryless

This class defines a simple mapping, with or without repetition.

1. *Identifier*: `memoryless<real>`, where:
   * `real` = `float` | `double` | `mpreal` | `mpgnu` | `logreal` |
     `logrealfast`,
   is the interface arithmetic type
1. *Encoder*: the finite state machine object defining the memoryless encoding
(c.f. [[Defining Encoders]])
1. *Block length*: input sequence length in timesteps. Note that if the encoder
has more than one input line, the actual message length will be a multiple of
this value.

### Uncoded

This class defines an uncoded transmission (output is copy of input).

1. *Identifier*: `uncoded<real>`, where:
   * `real` = `float` | `double` | `mpreal` | `mpgnu` | `logreal` |
     `logrealfast`,
   is the interface arithmetic type
1. *Alphabet size*: the alphabet size for input and output sequences
1. *Block length*: input (and output) sequence length in symbols

### Multi-block

This class defines a meta-codec that concatenates a number of blocks of the
underlying codec (for interleaving across blocks).

1. *Identifier*: `codec_multiblock<real>`, where:
   * `real` = `float` | `double` | `mpreal` | `mpgnu` | `logreal` |
     `logrealfast`,
   is the interface arithmetic type
1. *Version*: currently 1
1. *Underlying codec*: the `codec_softout` object defining a single encoding
block
1. *Number of blocks to aggregate*: the number of blocks from the underlying
codec to concatenate as a single block for this meta-codec

### Concatenated

This class defines a meta-codec that concatenates a sequence of codecs (with
intermediate mappers).

1. *Identifier*: `codec_concatenated<real>`, where:
   * `real` = `float` | `double` | `mpreal` | `mpgnu` | `logreal` |
     `logrealfast`,
   is the interface arithmetic type
1. *Version*: currently 1
1. *Number of concatenated codecs*: the number of `codec_softout` objects to
concatenate; a value of 1 is allowed, representing the degenerate case.
1. *Underlying codecs*: a sequence of `codec_softout` objects, to be
concatenated in the order given.
1. *Underlying mappers*: a sequence of `mapper` objects, where the first mapper
is used between the first and second codecs, the second mapper is used between
the second and third codecs, etc. (c.f. [[Defining Mappers]])
