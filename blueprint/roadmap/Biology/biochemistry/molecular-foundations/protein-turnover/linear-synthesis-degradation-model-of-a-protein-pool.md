# Linear synthesis–degradation model of a protein pool

The concentration $P$ of a protein is produced at a constant rate $s$ and lost at a rate proportional to $P$: $\dot P=s-kP$, with the explicit solution $P(t)=s/k+(P_0-s/k)\,e^{-kt}$.

**Definition.** Let $s\ge0$ (concentration per time) be the synthesis rate and $k>0$ (per time) the first-order rate constant of loss, which includes degradation and, in growing cells, dilution. The **linear synthesis–degradation model** of the concentration $P(t)\ge0$ of one protein is the initial value problem

$$\dot P(t)=s-k\,P(t),\qquad P(0)=P_0\ge0 .$$

For each $P_0\ge0$ it has the unique global solution

$$P(t)=\frac sk+\Big(P_0-\frac sk\Big)e^{-kt},\qquad t\ge0,$$

which stays nonnegative and converges to $s/k$ as $t\to\infty$ (with $s=0$ the loss alone, $P(t)=P_0e^{-kt}$).

The model assumes that synthesis does not depend on $P$ (no feedback) and that loss is first order in $P$ (no saturation of the degradation machinery); both are hypotheses of the model and may fail for a given protein.

## Context

Undergraduate biochemistry and systems biology. This is the usual starting model of protein turnover and of the response time of a gene product. It is a one-variable linear [rate law](../../../../Chemistry/chemical-kinetics/rate-laws/first-order-sol.md) with a constant source. The steady state and half-life are on the [next page](steady-state-level-and-half-life-of-a-protein-pool.md).

## Depends on

None.

## Proof depends on

None.

## Expansion

This page is a definition. The solution is checked by differentiation: $\dot P=-k\,(P_0-s/k)e^{-kt}=s-kP$ and $P(0)=P_0$; uniqueness is that of linear ordinary differential equations. Nonnegativity holds because $P(t)$ lies between $P_0$ and $s/k$, both $\ge0$.

## Sources

- R. T. Schimke and D. Doyle, "Control of enzyme levels in animal tissues", *Annual Review of Biochemistry* 39 (1970) 929–976, <https://doi.org/10.1146/annurev.bi.39.070170.004433> (enzyme level as the balance of a synthesis rate and a first-order degradation rate).
- U. Alon, *An Introduction to Systems Biology: Design Principles of Biological Circuits*, Chapman & Hall/CRC, Boca Raton, 2007, Chapter 2 (the production–degradation equation of a gene product with removal by degradation and dilution).
