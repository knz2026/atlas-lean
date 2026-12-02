# Catalysis leaves the equilibrium constant unchanged

A catalyst gives the reaction a new route and so changes the rate constants, but the equilibrium constant of $\mathrm S\rightleftharpoons\mathrm P$ stays $e^{-\Delta G^\circ/RT}$, which depends only on the standard Gibbs energies of $\mathrm S$ and $\mathrm P$. In the reversible Michaelis–Menten mechanism this is the Haldane relation, whose value does not involve the amount of enzyme.

**Setting.** All rate constants are positive, concentrations are in units of the standard concentration $c^\circ$ wherever a ratio of them is taken, and *balanced* means that a reversible step has equal forward and reverse mass-action rates (detailed balance).

**Statement.**

1. *One activated complex.* Let $\mathrm S\rightleftharpoons\mathrm P$ pass through one activated complex $\ddagger$, with forward and reverse [Eyring rate constants](eyring-rate-constant.md) $k_f,k_r$ of molecularities $m_f,m_r$, the same $\kappa$ and standard concentration $c^\circ$, and standard molar Gibbs energies $G_S,G_P,G_\ddagger$ at temperature $T$. Then
$$\frac{k_f}{k_r}=(c^\circ)^{m_r-m_f}\,e^{-\Delta G^\circ/RT},\qquad \Delta G^\circ=G_P-G_S,$$
which does not contain $G_\ddagger$. A catalysed route through a different activated complex, with the Gibbs energies of $\mathrm S$ and $\mathrm P$ unchanged, therefore has the same ratio $k_f/k_r$; lowering $G_\ddagger$ by $\delta$ multiplies both $k_f$ and $k_r$ by $e^{\delta/RT}$.
2. *Reversible Michaelis–Menten mechanism.* Let $\mathrm E+\mathrm S\rightleftharpoons\mathrm{ES}\rightleftharpoons\mathrm E+\mathrm P$ have forward and reverse mass-action constants $k_1,k_{-1}$ and $k_2,k_{-2}$, and put $K_c=\dfrac{k_1k_2}{k_{-1}k_{-2}}$. At every state $(s,c,e,p)\in(0,\infty)^4$ at which both steps are balanced, $p/s=K_c$, whatever the total enzyme $e+c$. Conversely, for every $s>0$ and $e>0$ there is exactly one pair $(c,p)$ of positive values that makes the state balanced, namely $c=k_1es/k_{-1}$ and $p=K_cs$. In the usual Michaelis–Menten notation, with $V_f=k_2e_T$, $V_r=k_{-1}e_T$, $K_{mS}=(k_{-1}+k_2)/k_1$ and $K_{mP}=(k_{-1}+k_2)/k_{-2}$ for total enzyme $e_T>0$, this reads $K_c=\dfrac{V_fK_{mP}}{V_rK_{mS}}$, with $e_T$ cancelling.
3. *Consistency with an uncatalysed route.* Add the uncatalysed steps $\mathrm S\to\mathrm P$ with constant $a>0$ and $\mathrm P\to\mathrm S$ with constant $b>0$. A state in $(0,\infty)^4$ at which all three reversible steps are balanced exists if and only if $k_1k_2\,b=k_{-1}k_{-2}\,a$, that is $K_c=a/b$ (the Wegscheider condition). At every such state $p/s=a/b$, with or without enzyme.

## Context

Undergraduate to graduate biochemistry. The statement that "enzymes do not change the equilibrium of a reaction" is part 1 for one barrier and part 3 for two routes: if the catalysed and uncatalysed routes join the same $\mathrm S$ and $\mathrm P$ at the same temperature, thermodynamic consistency forces their equilibrium constants to agree, and this is what the Haldane relation $K_c=V_fK_{mP}/(V_rK_{mS})$ expresses; an enzyme with kinetic constants violating it would have no thermodynamically consistent equilibrium. The enzyme speeds up the approach to equilibrium in both directions; it does not move the equilibrium. The Haldane relation itself, as a property of the equilibria of the reversible mechanism, is on [Haldane equilibrium constant $p/s$](../reversible-michaelis-menten-kinetics/haldane-div.md); this page adds the independence of the total enzyme, the single-barrier form, and the comparison with the uncatalysed route. If the mechanism is not at detailed balance (a driven system, with a steady circulating flux), part 3 does not apply and $p/s$ need not equal either constant.

## Depends on

- [Eyring rate constant from the free energy of activation](eyring-rate-constant.md)
- [Haldane equilibrium constant p/s at equilibria with e, s, k₋₁, k₋₂ ≠ 0](../reversible-michaelis-menten-kinetics/haldane-div.md)
- [Equilibria of the reversible field are the detailed-balanced states](../reversible-michaelis-menten-kinetics/rev-field-eq-zero-iff.md)

## Proof depends on

- [Eyring rate constant from the free energy of activation](eyring-rate-constant.md)
- [Haldane equilibrium constant p/s at equilibria with e, s, k₋₁, k₋₂ ≠ 0](../reversible-michaelis-menten-kinetics/haldane-div.md)
- [Equilibria of the reversible field are the detailed-balanced states](../reversible-michaelis-menten-kinetics/rev-field-eq-zero-iff.md)

## Expansion

Part 1: $k_f/k_r=(c^\circ)^{(1-m_f)-(1-m_r)}e^{-(G_\ddagger-G_S)/RT}e^{(G_\ddagger-G_P)/RT}=(c^\circ)^{m_r-m_f}e^{-(G_P-G_S)/RT}$, as the common factor $\kappa k_BT/h$ cancels. Part 2: balance of the two steps is $k_1es=k_{-1}c$ and $k_2c=k_{-2}ep$ (the [detailed-balanced states](../reversible-michaelis-menten-kinetics/rev-field-eq-zero-iff.md)); substituting $c=k_1es/k_{-1}$ into the second gives $k_2k_1es/k_{-1}=k_{-2}ep$, and dividing by $k_{-2}e>0$ gives $p=K_cs$. With $V_f/K_{mS}=k_1k_2e_T/(k_{-1}+k_2)$ and $V_r/K_{mP}=k_{-1}k_{-2}e_T/(k_{-1}+k_2)$ the quotient is $K_c$. Part 3: if all steps are balanced at a positive state, part 2 gives $p/s=K_c$ and the uncatalysed balance $as=bp$ gives $p/s=a/b$, so $K_c=a/b$. Conversely, when $K_c=a/b$, any state from part 2 also satisfies $as=bp$.

## Sources

- I. H. Segel, *Enzyme Kinetics: Behavior and Analysis of Rapid Equilibrium and Steady-State Enzyme Systems*, Wiley, New York, 1975 (the Haldane relationship between the kinetic constants of a reversible enzyme reaction and its equilibrium constant).
- J. B. S. Haldane, *Enzymes*, Longmans, Green and Co., London, 1930 (the relation between the kinetic constants of an enzyme and the equilibrium of its reaction).
- A. Cornish-Bowden, *Fundamentals of Enzyme Kinetics*, 4th ed., Wiley-Blackwell, Weinheim, 2012 (the Haldane relationships and the thermodynamic constraints on the rate constants of reversible mechanisms).
- R. Wegscheider, "Über simultane Gleichgewichte und die Beziehungen zwischen Thermodynamik und Reaktionskinetik homogener Systeme", *Zeitschrift für physikalische Chemie* 39 (1902) 257–303 (the cycle condition on rate constants of reaction cycles at equilibrium).
- E. E. Abali, S. D. Cline, D. S. Franklin and S. M. Viselli, *Lippincott Illustrated Reviews: Biochemistry*, 9th ed., Wolters Kluwer, 2025, Chapter 5, "Enzymes" (an enzyme accelerates the approach to equilibrium and does not change the equilibrium constant).
- D. L. Nelson and M. M. Cox, *Lehninger Principles of Biochemistry*, 8th ed., W. H. Freeman, 2021, Chapter 6, "Enzymes", Section 6.2, "How Enzymes Work" (a catalyst accelerates both directions and does not change the position of equilibrium).
- K. A. Dill and S. Bromberg, *Molecular Driving Forces: Statistical Thermodynamics in Biology, Chemistry, Physics, and Nanoscience*, 2nd ed., Garland Science, 2011, Chapter 19, "Chemical Kinetics & Transition States" (transition-state theory).
