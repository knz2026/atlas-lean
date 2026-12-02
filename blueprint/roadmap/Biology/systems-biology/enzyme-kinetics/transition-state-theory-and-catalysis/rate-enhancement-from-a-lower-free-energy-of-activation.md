# Rate enhancement from a lower free energy of activation

Two elementary steps of the same kind at the same temperature have rate constants whose ratio is $\exp(\Delta\Delta G^\ddagger/RT)$, the Boltzmann factor of the difference of their free energies of activation: at $298.15\ \mathrm K$ each $5.71\ \mathrm{kJ\,mol^{-1}}$ of barrier lowered speeds a step up by a factor of ten.

**Setting.** Take two elementary steps with [Eyring rate constants](eyring-rate-constant.md) $k_1,k_2$ and standard free energies of activation $\Delta G^\ddagger_1,\Delta G^\ddagger_2$, at the same temperature $T>0$, with the same molecularity $m$, the same standard concentration $c^\circ$ and the same transmission coefficient $\kappa$. Write $\Delta\Delta G^\ddagger=\Delta G^\ddagger_2-\Delta G^\ddagger_1$.

**Statement.**

1. $\dfrac{k_1}{k_2}=\exp\!\Big(\dfrac{\Delta\Delta G^\ddagger}{RT}\Big)$. In particular $k_1>k_2$ exactly when $\Delta G^\ddagger_1<\Delta G^\ddagger_2$.
2. Lowering the free energy of activation by $\delta>0$ at fixed $T$ multiplies the rate constant by $e^{\delta/RT}$. The factor is $10$ when $\delta=RT\ln 10$, which is $5.71\ \mathrm{kJ\,mol^{-1}}$ ($1.36\ \mathrm{kcal\,mol^{-1}}$) at $T=298.15\ \mathrm K$.
3. A rate constant $k_{\mathrm{cat}}$ of a catalysed step and a rate constant $k_{\mathrm{non}}$ of the corresponding uncatalysed step of the same molecularity compare in this way, with $\Delta G^\ddagger$ measured from the respective reactant states.

## Context

Undergraduate to graduate biochemistry. This is the quantitative meaning of the statement that an enzyme lowers the activation energy of a reaction. The ratio is a statement about two rate constants that are comparable (same molecularity and standard state); it is not a comparison of an enzyme-catalysed reaction rate with an uncatalysed one at given concentrations, which also depends on the amounts of enzyme and substrate. The same lowering of a single barrier speeds up the forward and the reverse step equally and leaves the equilibrium constant alone, as on [catalysis leaves the equilibrium constant unchanged](catalysis-leaves-the-equilibrium-constant-unchanged.md).

## Depends on

- [Eyring rate constant from the free energy of activation](eyring-rate-constant.md)

## Proof depends on

- [Eyring rate constant from the free energy of activation](eyring-rate-constant.md)

## Expansion

By the definition, $k_i=\kappa\,(k_BT/h)(c^\circ)^{1-m}e^{-\Delta G^\ddagger_i/RT}$ with all factors but the exponential common, so $k_1/k_2=e^{-(\Delta G^\ddagger_1-\Delta G^\ddagger_2)/RT}=e^{\Delta\Delta G^\ddagger/RT}$. For item 2, $e^{\delta/RT}=10$ gives $\delta=RT\ln 10$; with $R=8.314\ \mathrm{J\,mol^{-1}K^{-1}}$ and $T=298.15\ \mathrm K$, $RT\ln10=5.708\ \mathrm{kJ\,mol^{-1}}$, and dividing by $4.184\ \mathrm{kJ\,kcal^{-1}}$ gives $1.364\ \mathrm{kcal\,mol^{-1}}$.

## Sources

- H. Eyring, "The activated complex in chemical reactions", *The Journal of Chemical Physics* 3(2) (1935) 107–115, <https://doi.org/10.1063/1.1749604>.
- K. J. Laidler, *Chemical Kinetics*, 3rd ed., Harper & Row, New York, 1987, Chapter 4, "Theories of Reaction Rates", Section 4.5 (conventional transition-state theory) and Section 4.7 (thermodynamic formulation): the dependence of a rate constant on the free energy of activation.
- E. E. Abali, S. D. Cline, D. S. Franklin and S. M. Viselli, *Lippincott Illustrated Reviews: Biochemistry*, 9th ed., Wolters Kluwer, 2025, Chapter 5, "Enzymes" (enzymes accelerate reactions by lowering the free energy of activation).
- K. A. Dill and S. Bromberg, *Molecular Driving Forces: Statistical Thermodynamics in Biology, Chemistry, Physics, and Nanoscience*, 2nd ed., Garland Science, 2011, Chapter 19, "Chemical Kinetics & Transition States" (transition-state theory).
- D. L. Nelson and M. M. Cox, *Lehninger Principles of Biochemistry*, 8th ed., W. H. Freeman, 2021, Chapter 6, "Enzymes", Section 6.2, "How Enzymes Work" (reaction rate set by the activation free energy; a catalyst lowers it).
