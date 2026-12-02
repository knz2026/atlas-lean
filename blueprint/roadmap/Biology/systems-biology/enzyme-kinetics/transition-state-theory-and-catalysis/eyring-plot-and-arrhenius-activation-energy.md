# Eyring plot and the Arrhenius activation energy

Splitting the free energy of activation into an enthalpy and an entropy turns the Eyring rate constant into a straight line of $\ln(k/T)$ against $1/T$, and shows that the Arrhenius activation energy of that rate constant is $\Delta H^\ddagger+RT$.

**Setting.** Take a unimolecular step with the [Eyring rate constant](eyring-rate-constant.md) $k(T)=\kappa\,(k_BT/h)\,e^{-\Delta G^\ddagger/RT}$, and write $\Delta G^\ddagger=\Delta H^\ddagger-T\,\Delta S^\ddagger$ with the standard enthalpy of activation $\Delta H^\ddagger$ (J mol$^{-1}$) and entropy of activation $\Delta S^\ddagger$ (J mol$^{-1}$ K$^{-1}$). Assume $\kappa$, $\Delta H^\ddagger$ and $\Delta S^\ddagger$ do not depend on $T$ over the range considered. Define the Arrhenius activation energy of any positive rate constant $k(T)$ by $E_a=RT^2\,\dfrac{d\ln k}{dT}$.

**Statement.**

1. **Eyring plot.** For $T>0$,

$$\ln\frac{k}{T}=\ln\frac{\kappa k_B}{h}+\frac{\Delta S^\ddagger}{R}-\frac{\Delta H^\ddagger}{R}\cdot\frac1T,$$

so $\ln(k/T)$ is an affine function of $1/T$ with slope $-\Delta H^\ddagger/R$ and intercept $\ln(\kappa k_B/h)+\Delta S^\ddagger/R$.

2. **Activation energy.** $E_a=\Delta H^\ddagger+RT$.

3. **Arrhenius form.** $k(T)=A(T)\,e^{-E_a/RT}$ with $A(T)=e\,\kappa\,\dfrac{k_BT}{h}\,e^{\Delta S^\ddagger/R}$, where $e$ is Euler's number; $A(T)$ is proportional to $T$ and $E_a$ increases linearly with $T$.

For a step of molecularity $m\ge2$ in solution, with a fixed standard concentration $c^\circ$ in the definition of $\Delta G^\ddagger$, the factor $(c^\circ)^{1-m}$ is constant, so items 1–3 hold with it added to the intercept and to $A(T)$. The relation between $E_a$ and $\Delta H^\ddagger$ depends on the phase and molecularity (for example gas-phase bimolecular steps differ), so item 2 is stated here for the condensed-phase convention.

## Context

Undergraduate to graduate physical chemistry and enzymology. An Eyring plot is how $\Delta H^\ddagger$ and $\Delta S^\ddagger$ are read from measured rate constants at several temperatures. Because $E_a$ differs from $\Delta H^\ddagger$ by $RT$ (about $2.5\ \mathrm{kJ\,mol^{-1}}$ near $298\ \mathrm K$), an Arrhenius plot and an Eyring plot of the same data give activation parameters that differ slightly. The Arrhenius rate constant is positive and increases with temperature when $E_a>0$ ([the Arrhenius rate constant is positive](../../../../Chemistry/chemical-kinetics/arrhenius-law/arrhenius-pos.md), [it increases strictly with temperature](../../../../Chemistry/chemical-kinetics/arrhenius-law/arrhenius-strict-mono.md)); here $E_a$ itself depends on $T$.

## Depends on

- [Eyring rate constant from the free energy of activation](eyring-rate-constant.md)

## Proof depends on

- [Eyring rate constant from the free energy of activation](eyring-rate-constant.md)

## Expansion

Substituting $\Delta G^\ddagger=\Delta H^\ddagger-T\Delta S^\ddagger$ gives $k=\kappa\,(k_BT/h)\,e^{\Delta S^\ddagger/R}e^{-\Delta H^\ddagger/RT}$; taking logarithms and subtracting $\ln T$ gives item 1. Then $\ln k=\ln T+\text{const}-\Delta H^\ddagger/(RT)$, so $d\ln k/dT=1/T+\Delta H^\ddagger/(RT^2)$ and $RT^2\,d\ln k/dT=RT+\Delta H^\ddagger$, which is item 2. For item 3, $e^{-\Delta H^\ddagger/RT}=e^{-(E_a-RT)/RT}=e\cdot e^{-E_a/RT}$.

## Sources

- H. Eyring, "The activated complex in chemical reactions", *The Journal of Chemical Physics* 3(2) (1935) 107–115, <https://doi.org/10.1063/1.1749604>.
- K. J. Laidler and M. C. King, "Development of transition-state theory", *The Journal of Physical Chemistry* 87(15) (1983) 2657–2664, <https://doi.org/10.1021/j100238a002> (the thermodynamic form with $\Delta H^\ddagger$ and $\Delta S^\ddagger$ and the relation of the experimental activation energy to the enthalpy of activation).
- K. J. Laidler, *Chemical Kinetics*, 3rd ed., Harper & Row, New York, 1987, Chapter 4, "Theories of Reaction Rates", Section 4.5 (conventional transition-state theory) and Section 4.7 (thermodynamic formulation): the relation $E_a=\Delta H^\ddagger+RT$ for reactions in solution, and the Eyring plot.
- K. A. Dill and S. Bromberg, *Molecular Driving Forces: Statistical Thermodynamics in Biology, Chemistry, Physics, and Nanoscience*, 2nd ed., Garland Science, 2011, Chapter 19, "Chemical Kinetics & Transition States" (transition-state theory).
