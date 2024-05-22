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


## Class Hierarchy

Inner Codes for insertion/deletion correction are implemented as a
`stream_modulator` object, which itself is derived as follows:

`stream_modulator` → `informed_modulator` → `blockmodem`

The base class `blockmodem` defines an interface where a fixed-size block of
input symbols is represented by a block of channel symbols, where the alphabet
sizes are possibly different.
The `informed_modulator` adds a demodulation interface that can make use
of prior information, while `stream_modulator` adds support for stream
transmission and reception.

General notes and recommendations for all classes:
- Documentation is only given for the latest canonical representation.
- A comment phrased as a question indicates a boolean flag.
- It is suggested that the math used is `double` generally, and `float` for
the channel receiver metric computation, with normalization on.
- If there is any doubt with respect to math range problems, then use `double`
for the channel receiver metric computation and `logrealfast` otherwise
(without normalization should also be fine for `logrealfast`). This is
significantly slower (about 6x between `logrealfast` and `double` if memory
serves me right).

### DMinner

This class defines an encoding using a sparse code + distributed marker,
suitable for the BSID channel, with a bit-level (suboptimal) decoder,
according to Davey-MacKay model.

1. *Identifier*: `dminner<real>`, where:
   * `real` = `float` | `double` | `logrealfast`, is the arithmetic type for
   metric computations
1. *Version*: currently 4
1. *User threshold?*: if the flag is set, this is followed by two floating-point
   numbers, representing the threshold multipliers for the inner (forward and
   backward passes) and outer (results computation) loops respectively. If
   not set, these default to 1e-15 and 1e-6 respectively.
1. *Probability of channel event outside chosen limits*: the required
   probability of encountering a channel event outside the chosen limits.
   [normally 1e-10].
1. *Normalization?*: if the flag is set, the forward and backward metrics
   are normalized between time-steps, so that the sum of the metrics is equal
   to 1. This is necessary for floating-point types without an extended range
   (including `float` and `double`).
1. *n*: the number of bits in sparse (output) symbol
1. *k*: the number of bits in message (input) symbol
1. *Codebook type*:
   1. *Type 0*: a *sparse* codebook is generated internally by filling the
      codebook with the lowest-weight codewords available, in increasing
      numerical value. This type takes no further parameters.
   1. *Type 1*: a *user* codebook is defined by:
      1. a name (with no spaces), followed by
      1. a list of 2^k binary codewords; these are represented as bitfields,
         so that the lsb (transmitted first) is on the right hand side.
   1. *Type 2*: a *tvb* codebook is a sequence of codebooks, used in the order
      they are defined, with each new frame starting from the first
      codebook. These are defined by:
      1. a name (with no spaces), followed by
      1. the number of codebooks (count), followed by
      1. a list of count * 2^k binary codewords; as for the user codebook,
         these are represented as bitfields, so that the lsb (transmitted
         first) is on the right hand side.
1. *Marker type*:
   1. *Type 0*: a *random* marker consists of a random sequence of bits
      re-generated for every block. This type takes no further parameters.
   1. *Type 1*: a *zero* marker is effectively no marker at all.
      This type takes no further parameters.
   1. *Type 2*: a *symbol-alternating* marker uses no marker for the even
      symbols and a binary inversion for odd symbols.  This type takes no
      further parameters.
   1. *Type 3*: *modification vectors* are specified by:
      1. a count, followed by
      1. that number of bit-strings; these are used in order as a marker
         sequence. Every block starts using these from the beginning.


### Marker

This class defines an encoding using data bits + marker bits, bit-level MAP
decoder, according to Ratzer model.

1. *Identifier*: `marker<type,real,real2>`, where:
   * `type` = `bool` | `gf2` | `gf4` ..., is the channel symbol type
   * `real` = `float` | `double` | `logrealfast`, is the arithmetic type for
   forward/backward metric computations
   * `real2` = `float` | `double`, is the arithmetic type for receiver
   metric computations
1. *Version*: currently 2
1. *Probability of channel event outside chosen limits*: the required
   probability of encountering a channel event outside the chosen limits.
   Generally takes a value of 1e-10.
1. *Normalization?*: if the flag is set, the forward and backward metrics
   are normalized between time-steps, so that the sum of the metrics is equal
   to 1. This is necessary for floating-point types without an extended range
   (including `float` and `double`).
1. *Lookahead*: the number of codewords to look ahead when stream decoding.
   That is, the forward-backward algorithm is applied to the augmented frame,
   and the symbols decoded beyond the end of frame are then discarded. This
   improves the streaming performance at the end of frame.
1. *d*: the number of data symbols between markers
1. *m*: the number of marker symbols
1. *Marker type*:
   1. *Type 0*: a *random* marker consists of a random sequence of bits
      re-generated for every block. This type takes no further parameters.
   1. *Type 1*: a *user, sequential* marker is a sequence of marker vectors,
      used in the order they are defined, with each new frame starting from
      the first marker. These are defined by:
      1. a count, followed by
      1. that number of marker vectors, one on each line;
         these are represented as vectors, so that the lsb (transmitted
         first) is on the left hand side,
   1. *Type 2*: a *user, random* marker is a sequence of marker vectors,
      used in random order, with the sequence generated again for each block.
      These are defined in the same way as type 2.

### TVB

This class defines an encoding using a generalization of dminner construction,
with QIDS channel and some other options, uses a symbol-level (MAP) decoder.

1. *Identifier*: `tvb<type,real,real2>`, where:
   * `type` = `bool` | `gf2` | `gf4` ..., is the channel symbol type
   * `real` = `float` | `double` | `logrealfast`, is the arithmetic type for
   forward/backward metric computations
   * `real2` = `float` | `double`, is the arithmetic type for receiver
   metric computations
1. *Version*: currently 10
1. *Inner threshold*: floating-point number, representing the threshold
   multiplier for the inner (alpha and beta computation) loops.
   [normally 0 for no path truncation]
1. *Outer threshold*: floating-point number, representing the threshold
   multiplier for the outer (results computation) loop.
   [normally 0 for no path truncation]
1. *Probability of channel event outside chosen limits*: the required
   probability of encountering a channel event outside the chosen limits.
   Generally takes a value of 1e-10.
1. *Lazy Computation?*: flag indicating whether to lazily compute the gamma
   metric (as opposed to pre-computation). Speed implications of this
   depend on path truncation - for no path truncation, pre-computation
   is marginally faster on CPUs; speed difference on GPUs is unknown but
   is likely to be significant.  Note that batch results are cached and
   re-used for all storage modes, so that we still get the batch advantage.
   [recommended: only if using path truncation]
1. *Storage Mode*: storage / computation mode of gamma values.
   The gamma metric represents the only serious memory constraint on
   the MAP decoder, and its computation is generally the dominant CPU
   usage. This allows for a CPU-memory trade-off.
   [recommended: conditional, with a reasonable memory limit]
   1. *Mode 0*: *local* uses a much lower memory footprint, as each gamma
      value is re-computed for the alpha and beta+results computations.
   1. *Mode 1*: *global* is faster by a factor of 2.  (Originally this was
   a factor of 3; it was reduced to 2 by computing beta and results together).
   1. *Mode 2*: *conditional* is followed by the memory threshold in MiB;
      if the gamma matrix takes less than this amount of memory, global
      storage is used.
1. *Lookahead*: the number of codewords to look ahead when stream decoding.
   That is, the forward-backward algorithm is applied to the augmented frame,
   and the symbols decoded beyond the end of frame are then discarded. This
   improves the streaming performance at the end of frame.
1. *n*: the codeword length in symbols
1. *q*: the number of codewords
1. *Codebook type*:
   1. *Type 0*: a *sparse* codebook is generated internally by filling the
      codebook with the lowest-weight codewords available, in increasing
      numerical value. This type takes no further parameters.
   1. *Type 1*: a *random* codebook. In this case, each symbol is
      associated with a randomly generated codebook, where the only restriction
      is that no two codewords can be the same (ie the codebook is uniquely
      decodable). Everything is re-generated for every new block.
      This type takes no further parameters.
   1. *Type 2*: a *user, sequential* codebook is a sequence of codebooks,
      used in the order they are defined, with each new frame starting from
      the first codebook. These are defined by:
      1. a name (with no spaces), followed by
      1. the number of codebooks (count), followed by
      1. a list of count * 2^k binary codewords, each on a separate line;
         these are represented as vectors, so that the lsb (transmitted
         first) is on the left hand side.
   1. *Type 3*: a *user, random* codebook is a sequence of codebooks,
      used in random order, with the sequence generated again for each block.
      These are defined in the same way as type 2.
1. *Marker type*:
   1. *Type 0*: a *zero* marker is effectively no marker at all.
      This type takes no further parameters.
   1. *Type 1*: a *random* marker consists of a random sequence of bits
      re-generated for every block. This type takes no further parameters.
   1. *Type 2*: a *user, sequential* marker is a sequence of marker vectors,
      used in the order they are defined, with each new frame starting from
      the first marker. These are defined by:
      1. a count, followed by
      1. that number of marker vectors, one on each line;
         these are represented as vectors, so that the lsb (transmitted
         first) is on the left hand side,
   1. *Type 3*: a *user, random* marker is a sequence of marker vectors,
      used in random order, with the sequence generated again for each block.
      These are defined in the same way as type 2.

**Note:** The TVB class was implemented as a generalization of DMinner2 (now
obsolete). In generalizing, a decision was taken to harmonize the
available options, removing those that can be easily implemented in a
more general way.  This leads to some incompatibilities with the DMinner2
(and DMinner) serialization; note in particular that in TVB:
- there is no user-threshold flag (specification is mandatory)
- there is no normalization flag (we always normalize)
- there is no batch-computation flag (we always use batch computation)
- codebook and marker type fields have values incompatible with dminner/2
- codebook stored as vectors not bitfields (lsb is on left rather than
right). If converting from dminner/2 to this class, you need to reverse
all codebook strings. This can be easily achieved with the shared
`reverse.py` script (which can be added as a context command to geany).
- the symbol-alternating marker has been removed (can easily be recreated
as a user marker)

This note should only be useful when converting from one class to the
other - a script (`updatesystem.py`) was written to automate this process,
and all historical systems were already updated and canonicalized.
