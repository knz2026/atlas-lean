# Stepwise constants and statistical factors for identical sites

For $N$ identical sites whose intrinsic (site) constants depend only on how many sites are occupied, the stepwise macroscopic constants are $K_i=\frac{N-i+1}{i}\,k_i$, so even without cooperation the $K_i$ decrease with $i$, and cooperativity is read from the intrinsic constants $k_i$, not from the $K_i$.

**Setting.** Let a macromolecule have $N\ge1$ identical, distinguishable sites for a ligand at free concentration $x>0$, as for the [Adair binding polynomial](adair-binding-polynomial.md) $P(x)=\sum_i\beta_ix^i$ with $\beta_0=1$. Suppose each of the $\binom Ni$ species with a given set of $i$ occupied sites has the same equilibrium weight $\bigl(\prod_{j=1}^ik_j\bigr)x^i$ relative to the unliganded macromolecule, for intrinsic association constants $k_1,\dots,k_N>0$ ($k_i$ is the constant for binding to one particular vacant site when $i-1$ sites are occupied). Write $K_i=\beta_i/\beta_{i-1}$ for the stepwise macroscopic constants.

**Statement.**

1. $\beta_i=\binom Ni\prod_{j=1}^ik_j$ and $K_i=\dfrac{N-i+1}{i}\,k_i$ for $i=1,\dots,N$. Conversely, any positive $K_1,\dots,K_N$ arise from the intrinsic constants $k_i=\dfrac{i}{N-i+1}K_i$.
2. If $k_1=\dots=k_N=k$, the sites do not interact, $\beta_i=\binom Nik^i$, $P(x)=(1+kx)^N$, and $K_i=\frac{N-i+1}{i}k$ is strictly decreasing in $i$. For $N=4$ the factors are $K_1=4k$, $K_2=\tfrac32k$, $K_3=\tfrac23k$, $K_4=\tfrac14k$.
3. For $1\le i\le N-1$, $k_{i+1}>k_i$ (the next ligand binds more strongly to a given site) if and only if $\dfrac{K_{i+1}}{K_i}>\dfrac{i\,(N-i)}{(i+1)(N-i+1)}$. This threshold is below $1$, so a decreasing sequence $K_i$ does not by itself show negative cooperativity.

## Context

Undergraduate to graduate biochemistry. The factors $(N-i+1)/i$ count the ways of adding the $i$-th ligand relative to the ways of removing one, and make the macroscopic constants of a noncooperative protein unequal. The hemoglobin constants of the [four-site Adair curve](four-site-adair-curve-for-oxygen-binding-by-hemoglobin.md) are macroscopic constants of this kind. The hypothesis that all species with $i$ bound ligands have equal weight excludes, for example, models in which the sites differ in affinity.

## Depends on

- [Adair binding polynomial and fractional saturation](adair-binding-polynomial.md)

## Proof depends on

- [Adair binding polynomial and fractional saturation](adair-binding-polynomial.md)

## Expansion

Item 1: summing the weights of the $\binom Ni$ species with $i$ occupied sites gives $\beta_ix^i=\binom Ni\prod_{j\le i}k_j\,x^i$; then $K_i=\beta_i/\beta_{i-1}=\binom Ni\big/\binom N{i-1}\,k_i$ and $\binom Ni/\binom N{i-1}=(N-i+1)/i$. Item 2 is item 1 with equal $k_i$; the ratio $(N-i+1)/i$ is strictly decreasing in $i$. Item 3: $K_{i+1}/K_i=\dfrac{(N-i)\,i}{(i+1)(N-i+1)}\,\dfrac{k_{i+1}}{k_i}$, and the first factor is less than $1$ because $i(N-i)<(i+1)(N-i+1)$.

## Sources

- M. I. Stefan and N. Le Novère, "Cooperative binding", *PLoS Computational Biology* 9(6) (2013), e1003106, <https://doi.org/10.1371/journal.pcbi.1003106>, section "The Klotz Equation" (stepwise constants $K_i$; for identical sites with a microscopic association constant the expected values without cooperativity, and positive cooperativity as $K_i$ above them).
- J. Wyman and S. J. Gill, *Binding and Linkage: Functional Chemistry of Biological Macromolecules*, University Science Books, Mill Valley, 1990 (macroscopic and microscopic binding constants and statistical factors).
- I. M. Klotz, "The application of the law of mass action to binding by proteins; interactions with calcium", *Archives of Biochemistry* 9 (1946) 109–117.
- G. S. Adair, "The hemoglobin system. VI. The oxygen dissociation curve of hemoglobin", *Journal of Biological Chemistry* 63(2) (1925) 529–545, <https://doi.org/10.1016/S0021-9258(18)85018-9> (stepwise constants of successive oxygen binding).
- K. A. Dill and S. Bromberg, *Molecular Driving Forces*, 2nd ed., Garland Science, 2011, Chapter 28, "Multi-site & Cooperative Ligand Binding", sections "Binding Polynomials Are Used to Compute Binding Curves" and "'Cooperativity' Describes the Depletion of Intermediate States".
