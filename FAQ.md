## What are Deruptars?
Deruptars are Avatars derived from your Stacks (STX) Deposit Address.

## How many Deruptars are possible?
Deruptars have of 36 options (set) per slot (chest, eyes, glasses, hair, hat, skin, teeth): represented as 36 values:  `0-9` & `A-Z`

We might ask how many unique ways we can arrange 8 from that set. 

Each possible arrangement would be an example of a permutation. 

The complete list of possible permutations would be very long. 

When statisticians refer to permutations, they use a specific terminology. They describe permutations as `n` distinct objects taken `r` at a time. Translation: `n` refers to the number of objects from which the permutation is formed; and `r` refers to the number of objects used to form the permutation. 

### Consider the following: 
If permutations were formed from just 3 letters (A, B, and C), that would make `n = 3`; and if each permutation consisted of 2 letters, so `r = 2`.

The complete list of possible permutations would be: AA, AB, AC, BB, BA, BC, CC, CA, and CB. Making a total of 9 possible permutations.

A permutation is an arrangement of all or part of a set of objects, **with** regard to the order of the arrangement.

And since technically our permutation calculation needs also account for repetition.

This is a combinatorics problem. Since each digit can hold `26 letters` plus `10 numerals` there can be `36` possible values in a slot. 
There are `8` slots and repeats are allowed e.g. `11111111` ect. aka `(26+10) ^ 8`

In other words: `2,821,109,907,456` in maximum. 
