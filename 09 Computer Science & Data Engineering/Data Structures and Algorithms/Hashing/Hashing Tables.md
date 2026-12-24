---
title: "Hashing Tables"
domain: "Computer Science & Data Engineering"
course: "Data Structures and Algorithms"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
unit: "Hashing"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "Raúl's notes (MA3001B); Cormen et al., Introduction to Algorithms, 4e, ch. 11"
tags: [data-structures-algorithms]
---
## Definition
A hashing table consists of:
1. A hashing function that transforms keys to indexes
2. A list of buckets that contains the entries we wish to store.

Resolving collisions by keeping a list per index is called **separate chaining**. Compare with [[Dictionary]], which uses **open addressing** (one entry per slot, probe on collision).

Example: for list $L = [9, 43, 58, 71, 22, 94, 72, 4]$ and a hashing function $\mod 8$, we have. 
$$ \matrix{ 
	\text{Index} & \text{Bucket} \\ 
	0 & [72] \\ 
	1 & [9] \\ 
	2 & [58] \\ 
	3 & [43] \\ 
	4 & [4] \\ 
	5 & [] \\
	6 & [22, 94] \\ 
	7 & [71] 
}$$
 Example: Let $L = [0, 8, 16, 24, 32, 40, 48, 56]$. To construct the corresponding hashing function using $\mod 8$: $$ \matrix{
	\text{Index} & \text{Bucket} \\ 
	0 & [0,8,16,24,32,40,48,56] \\ 
	1 & [] \\
	2 & [] \\ 
	3 & [] \\ 
	4 & [] \\ 
	5 & [] \\ 
	6 & [] \\ 
	7 & []
}$$
This hashing function is useless **for this input**: every key is $\equiv 0 \pmod 8$, so everything lands in one bucket and lookup degrades to $O(n)$. Any fixed hash function has some input set like this. That is the motivation for choosing the function at random from a family.

**[[Universal Hashing]]**: for a prime $p \geq |U|$ (universe of keys), the family $$H = \{ h_{a,b}(x) = ((ax + b) \bmod p) \bmod m \;:\; a \in \{1,\dots,p-1\},\ b \in \{0,\dots,p-1\} \}$$ is universal: for any $x \neq y$, $\Pr_{a,b}[h_{a,b}(x) = h_{a,b}(y)] \leq \tfrac{1}{m}$. The theorem bounds the _expected_ number of collisions; it does not guarantee zero collisions for a particular $(a,b)$.

Taking $p = 71$ (prime, $\geq 57$), $a = 9$, $b = 1$, i.e. $h(x) = ((9x + 1) \bmod 71) \bmod 8$, we have 
$$ \matrix{ 
	\text{Index} & \text{Bucket} \\
	0 & [56] \\ 
	1 & [0] \\ 
	2 & [8] \\ 
	3 & [16] \\ 
	4 & [24] \\ 
	5 & [32] \\ 
	6 & [40] \\ 
	7 & [48] 
}$$
 This particular choice happens to be perfect (no collisions) on this set.

## Properties
### Expected cost with chaining
<!-- ADDED: canonical, not in source notes -->
Let $n$ keys be stored in $m$ buckets and $\alpha=n/m$ be the **load factor**. If the function is chosen from a universal family, looking up a key takes $O(1+\alpha)$ expected time.

*Proof.* Let $x$ be the key sought. The time is one hash plus the length of its bucket. For each stored key $y\ne x$ let $I_y=1$ if $h(y)=h(x)$, so $\mathbb E[I_y]\le1/m$. By linearity, the expected number of other keys in the bucket is at most $n/m=\alpha$. $\blacksquare$

If the table grows whenever $\alpha$ passes a constant, search, insertion and deletion are $O(1)$ expected, and insertion is amortized as in a [[Dynamic Array]].

### Expected number of collisions
<!-- ADDED: canonical, not in source notes -->
There are $\binom n2$ pairs and each collides with probability at most $1/m$, so the expected number of colliding pairs is at most
$$
\binom n2\frac1m .
$$
- With $m=n^2$ it is below $\tfrac12$. By Markov's inequality the probability of any collision is below $\tfrac12$, so a few random tries give a function with none.
- With $m=n$ it is below $n/2$: collisions are normal and must be handled.

### Chaining or open addressing
<!-- ADDED: canonical, not in source notes -->
| | Separate chaining | Open addressing |
|---|---|---|
| Collisions go to | a list in the bucket | another slot of the table |
| Load factor | may exceed 1 | must stay below 1 |
| Deletion | simple | needs a *deleted* mark |
| Memory | pointers and scattered nodes | contiguous |

### What it cannot do
<!-- ADDED: canonical, not in source notes -->
The order of the keys is lost, so finding the minimum, the next key or a range means reading everything. For those use a [[Binary Search Tree]] or a sorted list.

## See also
[[Linked List]], [[Congruence Relation]], [[Dictionary]], [[Universal Hashing]], [[Binary Search Tree]], [[Big-O Notation]], [[Injective, Surjective and Bijective Functions]], [[Cryptographic Hash Function]]
