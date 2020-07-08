# Overview of aHash's fallback algorithm

The fallback hash algorithm keeps a 64 bit state. That state is updated on every new chunk of data.
This is done as follows:
1. The new data is xored with the current state.
1. The resulting value is converted to a 128 bit number (with the upper 64 bits zeros)
1. The value is multiplied by a constant. (A [safe prime](https://en.wikipedia.org/wiki/Safe_prime))
1. The resulting upper 64 bits are xored with the resulting lower 64 bits and stored as the new state.

This has the goal of updating the buffer with a single multiply. FxHash does also uses a single multiply but is vulnerable to attack. To avoid this input needs to be masked to with an unpredictable value. This is what the xor in the first step achieves. 

Other hashes such as murmurhash have taken this approach but were found vulnerable to attack. The attack was based on the idea of reversing the pre-mixing (Which is necessarily reversible otherwise bits would be lost which could also be used to create collisions) then placing a difference in the highest bit before the multiply used to mix the data. Because a multiply can never affect the bits to the right of it, a subsequent update that also differs in this bit could result in a predictable collision.

This version avoids this vulnerability while still only using a single multiply. It takes advantage
of the fact that when a 64 bit multiply is performed the upper 64 bits are usually computed and thrown away. Instead it creates two 128 bit values where the upper 64 bits are zeros and multiplies them.
(The compiler is smart enough to turn this into a 64 bit multiplication in the assembly)
Then the upper bits are added to the lower bits to produce a single 64 bit result.

This is impervious to attack because every bit buffer at the end is dependent on every bit in
`new_data ^ buffer`. For example suppose two inputs differed in only the 5th bit. Then when the
multiplication is performed the `result` will differ in bits 5-69. More specifically it will differ by
2^5 * MULTIPLE. However in the next step bits 65-128 are turned into a separate 64 bit value. So the
differing bits will be in the lower 6 bits of this value. The two intermediate values that differ in
bits 5-63 and in bits 0-5 respectively get added together. Producing an output that differs in every
bit. The addition carries in the multiplication and at the end additionally mean that the even if an
attacker somehow knew part of (but not all) the contents of the buffer before hand,
they would not be able to predict any of the bits in the buffer at the end.

This also makes a good scrambling function. It is similar to a it helps to understand [multiply-with-carry PRNG](https://en.wikipedia.org/wiki/Multiply-with-carry_pseudorandom_number_generator) If the multiple is chosen well, this creates a long period, decent quality PRNG. The update function is equivalent to this except the `buffer`/`state` is being xored with each new block of data. In the event that data is all zeros, it is exactly equivalent to a MWC PRNG.

# Finalization

After the input has all been read in, the finalization step proceeds by performing this same operation using a random 64 bit key. (Similar to the above except the key takes the place of the next 64bits of data).

As outlined above this fully diffuses the state and the key across all bits of the output. 

Finally a data dependent rotation is preformed. So in addition to having the state fully defused across the output, output bits from different inputs do not align with one another.
