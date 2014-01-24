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

To illustrate how the framework can be extended we will implement the simplest
of codes, the `uncoded` code, where the information sequence is transmitted
as is and the received sequence is simply decoded by taking a hard decision.
This will illustrate several features and concepts of the framework without
getting bogged down in any implementation issues of an actual codec.
%
To make this exercise slightly more interesting, our implementation extends
the `codec_softout` abstract class rather than the plain `codec`
abstract class.
This class defines the interface for a soft-input, soft-output codec, and
allows us to look at some of the features used by most modern codes.

The main method that needs to be implemented for the encoding is the
`do_encode` method below.

```cpp
template <class dbl>
void uncoded<dbl>::do_encode(const array1i_t& src, array1i_t& enc)
   {
   // Copy input to output
   enc = src;
   }
```

Note the use of templates in the code fragment.
Throughout the framework, templates are used to provide support for a range of
code alphabets and numerical precisions with very little extra programming
effort.
The actual code alphabet and numerical precision are defined when the
templates are instantiated, and can be chosen at run-time as part of the
serialization process.

Decoding is implemented as a two-step process.
First, the decoder in initialized with the probabilities of the received
sequence.
For a soft-input, soft-output codec, the methods that need to be
implemented for this are the `do_init_decoder` methods below.

```cpp
template <class dbl>
void uncoded<dbl>::do_init_decoder(const array1vd_t& ptable)
   {
   // R is a private variable of the uncoded class
   R = ptable;
   }

template <class dbl>
void uncoded<dbl>::do_init_decoder(const array1vd_t& ptable, const array1vd_t& app)
   {
   // Initialize results to received statistics
   do_init_decoder(ptable);
   // Multiply with prior statistics
   R *= app;
   }
```

Note that this method is overloaded, having two implementations with different
parameters.
Therefore, two variants of this method need to be implemented:
one where only the channel statistics for the received sequence are available,
and another where prior probabilities for the transmitted sequence are
also given.
The latter interface is required for systems involving iteration between
the `modem` and `codec` components.

Next, the actual decoding takes place; this may be repeated a number of times
in an iteratively-decoded code, where each successive decoding makes use of
information from previous decodings.
For a soft-input, soft-output codec, the methods that need to
be implemented for this are the `softdecode` methods below.

```cpp
\begin{lstlisting}[float,
   caption=uncoded.cpp (decode),
   label=lst:uncoded-softdecode]
template <class dbl>
void uncoded<dbl>::softdecode(array1vd_t& ri)
   {
   // Set input-referred stats to stored values
   ri = R;
   }

template <class dbl>
void uncoded<dbl>::softdecode(array1vd_t& ri, array1vd_t& ro)
   {
   // Set input-referred stats to stored values
   ri = R;
   // Set output-referred stats to stored values
   ro = R;
   }
```

This method is also overloaded:
the first implementation computes the posterior probabilities of the decoded
sequence only, while the second one also computes the posterior probabilities
of the encoded sequence.
It is up to the calling class to decide which of these methods to use as there
may be a computational cost in computing both values when only one is needed.
For example, in the case of turbo codes, only the probabilities of the
information symbols are required as input to the next decoding stage while
the probabilities of the parity check symbols are not required.
On the other hand, with LDPC codes the Sum-Product Algorithm needs to compute
the probability of all symbols as everything is used in the next iteration.

The last two required functions provide serialisation support to the codec.
These allow the codec to be read in from file when setting up a simulation,
and also allow the server to send a serialised version of the system to be
simulated to its clients.
To achieve this, each component of the system needs to implement the
following two methods of the `serializable` abstract class.
In this example, the `serializable` interface is inherited through the
`codec` and thus the `codec_softout` class.
The first method writes the details of the codec to an output stream
(e.g. a file or a socket), while the second method reads the necessary
class parameters (and components, where applicable) from an input stream.
Both are shown below.

```cpp
template <class dbl>
std::ostream& uncoded<dbl>::serialize(std::ostream& sout) const
   {
   sout << "# Version" << std::endl;
   sout << 1 << std::endl;
   sout << "# Alphabet size" << std::endl;
   sout << q << std::endl;
   sout << "# Block length" << std::endl;
   sout << N << std::endl;
   return sout;
   }

template <class dbl>
std::istream& uncoded<dbl>::serialize(std::istream& sin)
   {
   // get format version
   int version;
   sin >> libbase::eatcomments >> version;
   // read the alphabet size and block length
   sin >> libbase::eatcomments >> q >> libbase::verify;
   sin >> libbase::eatcomments >> N >> libbase::verify;
   return sin;
   }
```

Note that the `libbase:eatcomments` manipulator filters out any comments
in the input stream.
There are some more boiler-plate methods that need to be implemented,
including methods to return a short description of the codec and methods to
return the length, dimension, and alphabet size of the code.

For such a templated class, the implementation file needs to contain explicit
instantiations of the different combinations of template parameters of
the codec.
The listing below shows how [Boost preprocessor metaprogramming](http://www.boost.org/doc/libs/release/libs/preprocessor/)
is used to create the various instances of the templated codec
which can then be serialized using the name of the class.

```cpp
namespace libcomm {

// Explicit Realizations
#include <boost/preprocessor/seq/for_each.hpp>
#include <boost/preprocessor/stringize.hpp>

using libbase::serializer;
using libbase::mpreal;
using libbase::mpgnu;
using libbase::logreal;
using libbase::logrealfast;

#define REAL_TYPE_SEQ \
   (float)(double) \
   (mpreal)(mpgnu) \
   (logreal)(logrealfast)

/* Serialization string: uncoded<real>
 * where:
 *      real = float | double | mpreal | mpgnu | logreal | logrealfast
 */
#define INSTANTIATE(r, x, type) \
   template class uncoded<type>; \
   template <> \
   const serializer uncoded<type>::shelper( \
      "codec", \
      "uncoded<" BOOST_PP_STRINGIZE(type) ">", \
      uncoded<type>::create); \

BOOST_PP_SEQ_FOR_EACH(INSTANTIATE, x, REAL_TYPE_SEQ)

} // end namespace
```

Finally, we must ensure that serialization system 'sees' an object of this
type on startup: this is done by adding an object of this type as a field
or parent class of `serializer_libcomm`.
For templated classes, it is enough to include an object with any of the
explicitly instantiated template parameters.
