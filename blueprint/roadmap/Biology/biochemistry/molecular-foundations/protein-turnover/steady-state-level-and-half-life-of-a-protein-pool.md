# Steady-state level and half-life of a protein pool

In the linear synthesis–degradation model the steady-state level is the synthesis rate divided by the loss rate constant, $P^*=s/k$, and the half-life is $t_{1/2}=\ln2/k$: the gap between $P$ and $P^*$ halves every $t_{1/2}$, whatever the starting amount.

**Setting.** Take the [linear synthesis–degradation model](linear-synthesis-degradation-model-of-a-protein-pool.md) $\dot P=s-kP$ with $s\ge0$, $k>0$ and $P(0)=P_0\ge0$. Define $P^*=s/k$ and $t_{1/2}=\ln2/k$.

**Statement.**

1. $P^*$ is the only constant solution, and $s=kP^*$: at the steady state the synthesis rate equals the loss rate, which is the turnover flux.
2. For every $t\ge0$, $P(t)-P^*=(P_0-P^*)\,2^{-t/t_{1/2}}$. In particular the gap $|P-P^*|$ is halved after each interval of length $t_{1/2}$ and $P\to P^*$.
3. With $s=0$ the pool decays as $P(t)=P_0\,2^{-t/t_{1/2}}$, so $t_{1/2}$ is the time for a pool to fall to half when synthesis stops. Starting from $P_0=0$ with $s>0$, $P(t)=P^*\,(1-2^{-t/t_{1/2}})$ reaches $P^*/2$ at $t=t_{1/2}$, and $P^*(1-2^{-n})$ after $n$ half-lives.
4. $P^*=s\,t_{1/2}/\ln2$: for a given half-life the steady-state level is proportional to the synthesis rate, and for a given synthesis rate it is proportional to the half-life.
5. *Dilution.* In cells growing exponentially at rate $\mu=\ln2/T_d$ (doubling time $T_d$), with $P$ a concentration per volume and the synthesis rate $s$ per volume constant, dilution adds a loss $\mu P$ to degradation at rate constant $k_{\mathrm{deg}}\ge0$, so $k=k_{\mathrm{deg}}+\mu$ and $t_{1/2}=\ln2/(k_{\mathrm{deg}}+\ln2/T_d)$. A protein that is not degraded ($k_{\mathrm{deg}}=0$) has $t_{1/2}=T_d$, and $t_{1/2}<T_d$ whenever $k_{\mathrm{deg}}>0$.

## Context

Undergraduate biochemistry and systems biology. The half-life here is that of the first-order loss in the model, not a measured half-life of every molecule: measured half-lives of proteins in tissues range widely, and degradation need not be first order. The same relation, with $k$ for a first-order reaction, is the [half-life of a first-order reaction](../../../../Chemistry/chemical-kinetics/rate-laws/first-order-sol-half-life.md). The result that the response time of a stable protein is about one cell generation is item 5 with $k_{\mathrm{deg}}=0$.

## Depends on

- [Linear synthesis–degradation model of a protein pool](linear-synthesis-degradation-model-of-a-protein-pool.md)

## Proof depends on

- [Linear synthesis–degradation model of a protein pool](linear-synthesis-degradation-model-of-a-protein-pool.md)

## Expansion

Item 1: $s-kP=0$ iff $P=s/k$. Item 2: by the explicit solution, $P(t)-P^*=(P_0-P^*)e^{-kt}$ and $e^{-kt}=2^{-t/t_{1/2}}$ because $kt_{1/2}=\ln2$. Item 3 is item 2 with $s=0$ ($P^*=0$) and with $P_0=0$ ($P-P^*=-P^*2^{-t/t_{1/2}}$). Item 4: $s/k=s\,t_{1/2}/\ln2$. Item 5: a volume growing as $V_0e^{\mu t}$ dilutes a fixed amount at rate $\mu$ per unit time, so $\dot P=s-k_{\mathrm{deg}}P-\mu P$; $\ln2/(k_{\mathrm{deg}}+\mu)<\ln2/\mu=T_d$ for $k_{\mathrm{deg}}>0$.

## Sources

- R. T. Schimke and D. Doyle, "Control of enzyme levels in animal tissues", *Annual Review of Biochemistry* 39 (1970) 929–976, <https://doi.org/10.1146/annurev.bi.39.070170.004433> (steady-state enzyme level from synthesis and first-order degradation; the approach to a new steady state at the rate of degradation).
- U. Alon, *An Introduction to Systems Biology: Design Principles of Biological Circuits*, Chapman & Hall/CRC, Boca Raton, 2007, Chapter 2 (the steady state of a gene product as production over removal, the response time $\ln2/\alpha$ with $\alpha$ the sum of the degradation and dilution rates, and a stable protein's response time of one cell generation).
- N. Chandar and S. Viselli, *Lippincott Illustrated Reviews: Cell and Molecular Biology*, 3rd ed., Wolters Kluwer, Chapter 12, "Protein Degradation" (background: cellular proteins are continually degraded and synthesized).
