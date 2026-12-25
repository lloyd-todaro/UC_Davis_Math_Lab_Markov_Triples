# Connectivity of Markoff Graphs mod p

Code, paper and poster from an undergraduate research project at the UC Davis Department of Mathematics (2026).

[Read the paper](https://www.math.ucdavis.edu/~dml/reportS26/Fuchs.pdf)

## The problem

For a prime p, the Markoff graph mod p has as its vertices the nonzero solutions of

    $$x^2 + y^2 + z^2 = xyz$$   over $/mathbb{F}_p$

with edges given by Vieta involutions. This project asks for which primes the graph is connected.

## Approach

We modify an algorithm of Daniel E. Martin. For each prime power d ≥ 5, it builds an integer matrix and checks that it has full rank. If the check passes for every such d up to a bound D, the graph is connected for every prime p such that 2·lcm(1, …, D) does not divide p² − 1.

Our changes make larger values of d practical:

- Moved the reduction cache from memory to an SQLite database, with an in-memory LRU cache for frequently used entries
- Reused the cache built for the largest degree across smaller values of d
- Used one eigenvalue per distinct rotation order
- Applied a trace map so that the computation works with integer coefficients

## Result

The paper reports connectivity for primes p < 2.43 × 10¹³. Previous work had checked all primes below 10⁶ (Brown) and proved connectivity for all primes above about 3.45 × 10³⁹² (Eddy et al.).

## Built with

SageMath (Python) and SQLite

## Authors

Reina Itakura, Matthew Phillips, Serena Sargent, Lloyd Todaro, Elinora Towne and Oscar Zhou

**Mentors:** Professor Elena Fuchs (faculty) and Thomas Allen (graduate)
