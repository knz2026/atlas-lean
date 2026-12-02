# Two-step irreversible inhibition scheme

An irreversible (time-dependent) inhibitor first binds the enzyme reversibly and then reacts with it to form a dead end, $\mathrm E+\mathrm I\rightleftharpoons\mathrm{EI}\to\mathrm{E\text{–}I}$; the enzyme is lost over time, at a rate set by $k_{\mathrm{inact}}$ and the constant $K_I=(k_{-1}+k_{\mathrm{inact}})/k_1$.

**Definition.** Let $k_1>0$ (M$^{-1}$s$^{-1}$), $k_{-1}\ge0$ and $k_{\mathrm{inact}}>0$ (s$^{-1}$). The scheme is

$$\mathrm E+\mathrm I\ \underset{k_{-1}}{\overset{k_1}{\rightleftharpoons}}\ \mathrm{EI}\ \xrightarrow{\;k_{\mathrm{inact}}\;}\ \mathrm{E\text{–}I},$$

where $\mathrm{E\text{–}I}$ is the inactivated enzyme, which does not return to $\mathrm E$. The **Kitz–Wilson constant** is

$$K_I=\frac{k_{-1}+k_{\mathrm{inact}}}{k_1}\quad(\mathrm M),$$

and the **second-order inactivation efficiency** is $k_{\mathrm{inact}}/K_I$ (M$^{-1}$s$^{-1}$). The inhibitor is in large excess, so its concentration $i>0$ is held constant (pseudo-first-order conditions), and no substrate is present. With $e,y,z$ the concentrations of $\mathrm E$, $\mathrm{EI}$ and $\mathrm{E\text{–}I}$ and $e_T=e+y+z$ the total enzyme, mass action gives the linear system

$$\dot e=-k_1i\,e+k_{-1}y,\qquad \dot y=k_1i\,e-(k_{-1}+k_{\mathrm{inact}})\,y,\qquad \dot z=k_{\mathrm{inact}}\,y,$$

and the **residual activity** at time $t$ is the fraction of enzyme not yet inactivated, $\rho(t)=(e(t)+y(t))/e_T$, counting $\mathrm{EI}$ as active enzyme, since it dissociates when the sample is diluted into the assay.

$K_I$ is not the dissociation constant $k_{-1}/k_1$ of $\mathrm{EI}$: it also contains $k_{\mathrm{inact}}$, and the two agree approximately when $k_{\mathrm{inact}}\ll k_{-1}$. The special case with no preliminary complex is a single second-order step $\mathrm E+\mathrm I\to\mathrm{E\text{–}I}$; with the inhibitor in excess it is the [pseudo-first-order approximation](../../../../Chemistry/chemical-kinetics/rate-laws/pfo-sol.md), $e(t)=e(0)\,e^{-k_ii\,t}$ for the second-order rate constant $k_i$, a first-order decay with half-life $\ln2/(k_ii)$.

## Context

Undergraduate to graduate enzymology and pharmacology. Time-dependent inactivation of this kind describes covalent drugs and mechanism-based inactivators; its parameters are $k_{\mathrm{inact}}$ and $K_I$, rather than the single constant of a reversible inhibitor on the [linear mixed-inhibition rate law](linear-mixed-inhibition-rate-law.md). The experimental protocol (pre-incubation, dilution into substrate, protection by substrate) is outside this page; the [observed rate constant](observed-inactivation-rate-constant-kinact-ki.md) is the quantity measured.

## Depends on

None.

## Proof depends on

None.

## Expansion

This page is a definition. A formal counterpart states the three-variable linear system with $k_1,k_{\mathrm{inact}},i>0$ and $k_{-1}\ge0$, its unique solution for any initial state, and $K_I$ as a defined constant.

## Sources

- R. Kitz and I. B. Wilson, "Esters of methanesulfonic acid as irreversible inhibitors of acetylcholinesterase", *Journal of Biological Chemistry* 237(10) (1962) 3245–3249, <https://doi.org/10.1016/S0021-9258(18)50153-8> (the two-step scheme with reversible complex and first-order inactivation, and the constants $K_I$ and $k_{\mathrm{inact}}$ read from the dependence of the observed rate on inhibitor concentration).
- R. A. Copeland, *Evaluation of Enzyme Inhibitors in Drug Discovery: A Guide for Medicinal Chemists and Pharmacologists*, 2nd ed., Wiley, 2013, Chapter 9, "Irreversible Enzyme Inactivators", Section 9.1, "Kinetic Evaluation of Irreversible Enzyme Inactivators" (the two-step scheme, $k_{\mathrm{inact}}$, $K_I$ and $k_{\mathrm{obs}}$).
- R. B. Silverman, *Mechanism-Based Enzyme Inactivation: Chemistry and Enzymology*, vols. I and II, CRC Press, Boca Raton, 1988 (kinetics of enzyme inactivation by mechanism-based inactivators).
