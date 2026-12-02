# Eyring rate constant from the free energy of activation

In transition-state theory the rate constant of an elementary step is $\kappa\,k_BT/h$ times the Boltzmann factor of the standard free energy of activation, so a lower free-energy barrier gives a larger rate constant, exponentially.

**Definition.** Let $T>0$ (K) be the temperature, $c^\circ>0$ a fixed standard concentration (conventionally $1\ \mathrm{mol\,L^{-1}}$), $m\ge 1$ the molecularity of an elementary step (the number of reactant molecules that come together), and $\Delta G^\ddagger\in\mathbb R$ (J mol$^{-1}$) its **standard molar free energy of activation**: the standard Gibbs energy of the activated complex minus that of the reactants, at temperature $T$ and standard concentration $c^\circ$. Let $\kappa\in(0,1]$ be the transmission coefficient, and let $k_B$, $h$ and $R$ be the Boltzmann, Planck and gas constants. The **Eyring rate constant** is

$$k(T)=\kappa\,\frac{k_BT}{h}\,(c^\circ)^{1-m}\,\exp\!\Big(-\frac{\Delta G^\ddagger}{RT}\Big),$$

in units $(\mathrm{mol\,L^{-1}})^{1-m}\,\mathrm s^{-1}$, so a unimolecular step ($m=1$) has $k=\kappa\,(k_BT/h)\,e^{-\Delta G^\ddagger/RT}$ in $\mathrm s^{-1}$. At fixed $T$, $\kappa$, $m$ and $c^\circ$, $k$ is positive and strictly decreasing in $\Delta G^\ddagger$.

The theory assumes that the activated complexes are in quasi-equilibrium with the reactants and that a fraction $\kappa$ of those crossing the barrier reach the products; these are modelling hypotheses, and $\kappa=1$ is the usual default. The quantity $\Delta G^\ddagger$ depends on the temperature and on the standard state; its split into enthalpy and entropy is on the [Eyring plot page](eyring-plot-and-arrhenius-activation-energy.md).

## Context

Undergraduate to graduate physical chemistry and enzymology. Eyring's 1935 treatment and the independent one of Evans and Polanyi give this form. The empirical [Arrhenius law](../../../../Chemistry/chemical-kinetics/arrhenius-law/README.md), $k=A\,e^{-E_a/RT}$, is its counterpart with a free parameter $A$; the Eyring form makes the prefactor proportional to $T$ when the activation enthalpy and entropy of the next page do not depend on temperature. In biochemistry the same form is used to compare an uncatalysed step with an enzyme-catalysed one ([rate enhancement](rate-enhancement-from-a-lower-free-energy-of-activation.md)).

## Depends on

None.

## Proof depends on

None.

## Expansion

This page is a definition. The monotonicity in $\Delta G^\ddagger$ is that of $x\mapsto e^{-x/RT}$ for $R,T>0$. A formal counterpart takes $\kappa,T,c^\circ,R,k_B,h>0$ as real parameters and $\Delta G^\ddagger$ as a real number.

## Sources

- H. Eyring, "The activated complex in chemical reactions", *The Journal of Chemical Physics* 3(2) (1935) 107–115, <https://doi.org/10.1063/1.1749604> (the rate of reaction as $k_BT/h$ times the concentration of activated complexes, expressed through their equilibrium with the reactants).
- K. J. Laidler and M. C. King, "Development of transition-state theory", *The Journal of Physical Chemistry* 87(15) (1983) 2657–2664, <https://doi.org/10.1021/j100238a002> (the Eyring equation with the transmission coefficient, and its history with the work of Evans and Polanyi).
- K. J. Laidler, *Chemical Kinetics*, 3rd ed., Harper & Row, New York, 1987, Chapter 4, "Theories of Reaction Rates", Section 4.5 (conventional transition-state theory) and Section 4.7 (thermodynamic formulation): transition-state theory and the thermodynamic formulation with $\Delta G^\ddagger$, $\Delta H^\ddagger$ and $\Delta S^\ddagger$.
- M. G. Evans and M. Polanyi, "Some applications of the transition state method to the calculation of reaction velocities, especially in solution", *Transactions of the Faraday Society* 31 (1935) 875–894, <https://doi.org/10.1039/TF9353100875>.
- E. E. Abali, S. D. Cline, D. S. Franklin and S. M. Viselli, *Lippincott Illustrated Reviews: Biochemistry*, 9th ed., Wolters Kluwer, 2025, Chapter 5, "Enzymes" (the free energy of activation as the barrier that an enzyme lowers).
- K. A. Dill and S. Bromberg, *Molecular Driving Forces: Statistical Thermodynamics in Biology, Chemistry, Physics, and Nanoscience*, 2nd ed., Garland Science, 2011, Chapter 19, "Chemical Kinetics & Transition States" (transition-state theory).
