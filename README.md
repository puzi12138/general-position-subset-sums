**English** · [简体中文](README.zh-CN.md) · [Public research catalogue](https://github.com/puzi12138/math-research)

# Subset sums of vectors in three-dimensional general position

How few distinct sums can the subsets of $`n`$ vectors in $`\mathbb R^3`$ produce if every three distinct vectors are linearly independent? For every $`n\ge3`$, the minimum is $`\Theta(n^5)`$. The empty subset is included, and equal sums are counted once. The proof gives an absolute lower bound of order $`n^5`$ and a matching construction from a parabola modulo a prime. This establishes Conjecture 5.1 of Carpenter, Defant and Kravitz. [Read the proof](proofs/general-position-subset-sums/proof.md) · [Original conjecture, Section 5.3](https://arxiv.org/html/2605.05498v2#S5.SS3)

## Sums of a fixed number of vectors

Let $`M(n,j)`$ denote the minimum number of distinct sums obtained by choosing exactly $`j`$ different vectors. The same minimum is obtained for $`n`$ points in the real plane with no three collinear. Taking complements pairs the layers of sizes $`j`$ and $`n-j`$, so write $`h=\min(j,n-j)`$.

| Layer | Result |
| --- | --- |
| $`\sqrt n\le h\le n/2`$ | $`M(n,j)=\Theta(h^2n^2)`$. [Proof and planar reduction](proofs/general-position-subset-sums/sparse-layer.md) |
| $`n^{1/6}\le h\le\sqrt n`$ | $`M(n,j)=\Theta(h^3n^{3/2})`$. [Proof and matching construction](proofs/general-position-subset-sums/sixth-root-layer.md) |
| $`h=\lfloor n^{1/10}\rfloor`$ | $`n^{26/15}\ll M(n,j)\ll n^{9/5}`$. Whether the lower bound is sharp is equivalent to a four-dimensional grid problem. [Bounds and equivalences](proofs/general-position-subset-sums/tenth-root-layer.md) |
| $`2\le h=n^{o(1)}`$ | $`M(n,j)=n^{1+o(1)}`$. [Bounds for very thin layers](proofs/general-position-subset-sums/very-thin.md) |

## Caps in four-dimensional integer boxes

A cap is a set containing at most two points on every real line. Write $`F_4(L)`$ for the largest size of a cap in $`\{0,\ldots,L-1\}^4`$. The construction with eight diagonal directions gives a lower bound of $`(15\cdot2^{5/3}/16-o(1))L^{8/3}`$ for all large integer side lengths. The elementary upper bound is $`2L^3`$. The exact growth exponent remains open. [Construction and limit of the normalized capacity](proofs/general-position-subset-sums/affine-caps.md)

- [Grid colorings, lifting, and the relation to fixed-size sums](proofs/general-position-subset-sums/grid-capacity.md)
- [Explicit lattice bases for the construction](proofs/general-position-subset-sums/cap-lattice-bases.md)
- [Planar projections that identify two grid points](proofs/general-position-subset-sums/cap-projections.md)
- [Caps on convex boundaries and in boundary neighborhoods](proofs/general-position-subset-sums/convex-boundary.md)
- [Caps on cones over finite projective caps](proofs/general-position-subset-sums/projective-cones.md)
- [Zero density on separated cubic graphs](proofs/general-position-subset-sums/cubic-density.md)
