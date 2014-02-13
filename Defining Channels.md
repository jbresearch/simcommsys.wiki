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

Channels with synchronization errors are generally implemented as a
`channel_stream` object, which itself is derived as follows:

`channel_stream` → `channel_insdel` → `channel`

The base class `channel` defines an interface where a fixed-size block of
channel symbols is corrupted by the channel model, resulting in an equal-size
block of channel symbols.
The `channel_insdel` adds an interface to determine the actual channel
drift at given positions of the transmitted frame, while `channel_stream`
adds an interface to determine the expected drift pdf at the end of frame.

General notes and recommendations for all classes:
- Documentation is only given for the latest canonical representation.
- A comment phrased as a question indicates a boolean flag.
- It is suggested that the math used is `double` generally.
- If there is any doubt with respect to math range problems, then use
`logrealfast` (without normalization should also be fine). This is
significantly slower (about 6x between `logrealfast` and `double` if memory
serves me right).

### Additive White Gaussian Noise

This class defines an Additive White Gaussian Noise channel.

1. *Identifier*: `awgn`
1. This channel requires no further parameters

### Additive Laplacian Noise

This class defines an Additive Laplacian Noise channel.

1. *Identifier*: `laplacian<type,container>`, where:
   * `type` = `int` | `float` | `double` | `sigspace`,
   is the channel symbol type
   * `container` = `vector` | `matrix`,
   is the shape of the input/output sequences
1. This channel requires no further parameters

### *q*-ary Erasure Channel

This class defines an abstract channel, where symbol corruption causes the
symbol to be erased (i.e. the receiver knows that there should be a symbol
there but has no information on what it could be).

1. *Identifier*: `qec<type>`, where:
   * `type` = `erasable<bool>` | `erasable<gf2>` | `erasable<gf4>` ...,
   is the channel symbol type
1. This channel requires no further parameters

### *q*-ary Symmetric Channel

This class defines an abstract channel, where symbol corruption causes the
symbol to be replaced by another symbol (with equal probability for each
possible replacement).

1. *Identifier*: `qsc<type>`, where:
   * `type` = `bool` | `gf2` | `gf4` ...,
   is the channel symbol type
1. This channel requires no further parameters

### *q*-ary Insertion Deletion Substitution Channel

Implements a *q*-ary extension of the channel with unbounded random insertion,
deletion and substitution errors as described in:
[Davey, M.C. and Mackay, D.J.C., "Reliable communication over channels with
insertions, deletions, and substitutions," IEEE Transactions on Information
Theory, vol.47, no.2, pp.687-698, Feb 2001]
(http://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=910582&isnumber=19638)

1. *Identifier*: `qids<type,real>`, where:
   * `type` = `bool` | `gf2` | `gf4` ...,
   is the channel symbol type
   * `real` = `float` | `double` | `mpgnu` | `logrealfast` (last two on CPU only),
   is the arithmetic type for internal computation
1. *Version*: currently 3
1. *Vary Ps?*: flag indicating that substitution probability should vary
with simulation parameter
1. *Vary Pd?*: flag indicating that deletion probability should vary with
simulation parameter
1. *Vary Pi?*: flag indicating that insertion probability should vary with
simulation parameter
1. *Cap on m1_max*: the maximum number of successive insertions to consider
when using the trellis receiver, or zero to indicate that there should be
no limit
1. *Fixed Ps value*: fixed substitution probability to use if this should
not be varied with simulation parameter
1. *Fixed Pd value*: fixed deletion probability to use if this should not
be varied with simulation parameter
1. *Fixed Pi value*: fixed insertion probability to use if this should not
be varied with simulation parameter
1. *Mode for receiver*: can be one of:
   * *Mode 0: trellis* is the one described in the ICC paper where we presented the MAP decoder
   * *Mode 1: lattice* is the complete lattice traversal described by Bahl et al.
   * *Mode 2: lattice corridor* is the corridor-constrained lattice traversal
   described in our later paper (currently under review); this is the fastest
   method, and is generally recommended

### Bit-Patterned Media Recording

This class implements the BPM recording channel using an extension of the
*K*-ary Markov state channel described in:
[Iyengar, A.R., Siegel, P.H. and Wolf, J.K., "Write Channel Model for
Bit-Patterned Media Recording," IEEE Transactions on Magnetics, vol.47, no.1,
pp.35-45, Jan. 2011]
(http://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=5676449&isnumber=5676431)

The extension allows the Markov state to take negative values as well as
zero and positive values, effectively allowing deletion-before-insertion.

**Note:** Unlike the BSID and QIDS channels, this model has no concept
of stream operation, as at the receiving end, a full sector will always
be retrieved.

1. *Identifier*: `bpmr`
1. *Version*: currently 1
1. *Zmin*: Minimum value of Markov state (equal to K-1 in Iyengar paper)
1. *Zmax*: Maximum value of Markov state (0 for Iyengar model, otherwise negative)
1. *Vary Pd?*: flag indicating that deletion probability should vary with
simulation parameter
1. *Vary Pi?*: flag indicating that insertion probability should vary with
simulation parameter
1. *Fixed Pd value*: fixed deletion probability to use if this should not
be varied with simulation parameter
1. *Fixed Pi value*: fixed insertion probability to use if this should not
be varied with simulation parameter
