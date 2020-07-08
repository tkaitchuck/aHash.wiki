# Overview

[Previous attacks on hashmaps](https://emboss.github.io/blog/2012/12/14/breaking-murmur-hash-flooding-dos-reloaded/) have relied on several steps to make the attack effective:
1. Reversing "premixing" so that only a fixed bit can be changed.
2. Targeting a differential to change one bit that will not subsequently mix in a way that affects other bits.
3. Sending a second difference in input which cancels out the effect the earlier change had on the intermediate state.
4. Chaining many such sequences to turn a pair of colliding values into a vast number.

aHash is designed to prevent each of these steps.

# Avoiding reversible premixing

When mixing data in a hash function, it is desirable to not prematurely throw away bits, because to do so is to loose entropy and will inevitably lead to collisions. This however has an unfortunate consequence, it means that such operations are (at least in principal) reversible. If by no other way, then by building up a table of what every input maps to.

For example murmurHash did the following to mix new input in the variable `data`:
```
        data = data.wrapping_mul(0xc6a4a7935bd1e995);
        data = data ^ (data >> 47);
        data = data.wrapping_mul(0xc6a4a7935bd1e995);
        state ^= data;
```
This is undoubtedly a great mixing function, it doesn't throw away bits, most bits end up being affect by most others, it is portable, and even fairly fast. The problem it that it is not at all key dependent. So someone just wrote some code to reverse this first part, then it is easy to control exactly what bits in `state` are changed. If murmur hash had reversed the order of these operations. IE:
```
        state ^= data;
        state = state.wrapping_mul(0xc6a4a7935bd1e995);
        state = state ^ (state >> 47);
        state = state.wrapping_mul(0xc6a4a7935bd1e995);
```
The attacks used against it would not have been possible because the mixing is done after the data is combined with information the attacker does not know.

aHash avoids this by always immediately combining the incoming data with something derived from a secret key to prevent this problem. 

Additionally aHash has the advantage that it is explicitly not committed to a fixed standard. If such a bug were found in it, it would be immediately patched, where as with most hashing algorithms, we would just be stuck with the vulnerability until all code is ported to a new hashing algorithm.

# Differential analysis

The next step in an attack is based on Differential analysis. The basic idea is, given two inputs which are identical except in one particular place, track the subsequent changes that occur.
In the case of hashing algorithms this is done to try to a way to provide input that will affect only a small number of bits in the intermediate state, in the hope that this can lead to a collision later.


...
![Empty array](https://docs.google.com/drawings/d/e/2PACX-1vQL3iEYBwOs-HAFTnizKIJq-E7RnZxkVRhtxTNUO2oN4YCth89uU2B0b1luqP16WSUS7TGY-k6KYPxn/pub?w=960&h=720)
![Step 1](https://docs.google.com/drawings/d/e/2PACX-1vRZKfq376AjMi3iYlCCpgSnc5N2xBASPt3qWNfnu1qFNdtTS18OrF0BFpgP9Sext-o1S6jhXkXwHXsu/pub?w=960&h=720)
![Step 2](https://docs.google.com/drawings/d/e/2PACX-1vTrsGM8cuQn5kReEjMS2FwrkDyKUoXuAb2ScRuJiy-2H8zn9MH0xhyOzDXa3_EGb98Z0lc7niuz4YJt/pub?w=960&h=720)
![Step 3](https://docs.google.com/drawings/d/e/2PACX-1vTYMFZsy51YHfnpa72dmAYktBjt8Gk7NhXvkM3V0vZWKkRJV7yhnJdTKkQL_eP98VirmQvWd6kSlcJ-/pub?w=960&h=720)
![step 4](https://docs.google.com/drawings/d/e/2PACX-1vRTPt_3ZjEtEV0RzITdM-4j4Jjhc6SPER-Ya5t2lGj2Af-PR3zSaRIWztjit-NasMsy_1mRq2dIN7NO/pub?w=960&h=720)