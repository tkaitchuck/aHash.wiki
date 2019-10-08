# Let's say we want to generate a collision
If we have a single item say a u64 or a u32 or a < 16 byte string we're imminently in trouble.
aHash works by taking:
`AES(AES(AES(AES(AES(block1 ^ initValue, key), block2), key), block3), key)` etc and then finally doing `truncate(AES(encodedData, key))` to get the final hash. So if we're limited to one block, then the process amounts to `aes(aes(someValue ^ data, key), key)` which is fully reversible, so there is no opportunity to induce a full collision. 

What's more two rounds of AES will fully defuse the input, leaving the output unpredictable. This rules out even a partial collision, if the attacker does not know the key or initial value.

## Using more than one block
Let's say we have two inputs that are two blocks each. Can we get them to produce the same hash code?
Well we can't for the same reason as above if we only edit the final block. So we have to edit both blocks in such a way that the changes in the second happen to cancel out the difference resulting from the first block. It will have to cancel out ever bit of difference, though otherwise the final two rounds will defuse any remaining difference over the entire output.

## Is generating this kind of attack possible?
Almost certainly not. After 2 AES rounds the output is fully diffused. So a change in any bit can end up changing any or all of the 128 bits in the intermediate state.

In order to make a large number of collisions we would need to be able to guess with high probability which of the 2^128 values will cancel the change in the input from the previous block. If that could be done it would be possible to produce 'chains' where the one pair or the other of colliding blocks are used over and over. Then it would be possible to produce 2^(L/2) collisions of length L blocks. 

Previous hashes such as MurmurHash2 and FxHash are vulnerable to this sort of scheme, because one bit in the input (the high order bit) only affected itself. So to produce a collision you only had to work with that one bit. With 128 bits it's much harder. 

Probabilistically predicting the corresponding internal state bits of the cipher text following 2 AES rounds without knowing the key, would be a HUGE problem for AES. 

## Limitations on severity of an attack.
Supposing someone came up with a better than random guessing version of this attack. How many values could they create that collided with the same key?

Suppose for example that instead of 1/2^32 probability of canceling out the change from the previous block someone found a way to reduce this to 1/4. This would probably be a big deal in terms of attacking AES and it would certainly make the news. But what would it mean for aHash?

This means that they could produce 2 32byte inputs that have a 1/4 change of both colliding, or 4 64byte inputs that have a 1/16 chance of all colliding, etc. (Assuming the 1/4th probability is correlated, which is generous)

Even with such an attack to produce 1024 collisions (the point where it just barely would start to impact latency) the odds of the attack working are less than 1 in a million, and it would require transmitting 16MB of data. (The network bandwidth of which is a much bigger attack than the resulting minor CPU usage that would occur assuming it worked)

So even with a very strong attack on AES, it would lead to no practical DOS attacks on aHash based HashMaps.

# Directly attacking reduced round AES
So attacks will likely be limited to differential or square attacks against the key. Collisions can be obtained if the attacker can obtain the key.

This is substantially harder than just attacking a 2 round version of AES, because in addition to not knowing the key, the attacker cannot see either the plain text or the encrypted text. So this would mean an attack would be based _Chosen Difference_. However to mount an attack, the attacker would need to see the output.

Normally in a hashmap, the output is not even stored, so in theory this should not be a problem. However if the iteration order of the map is inadvertently exposed, several of the lower bits corresponding to the keys. For this reason this is explicitly warned against. However even in the worst case an attacker could see all 64 bits of output of the hash function which is not the whole AES output. 

