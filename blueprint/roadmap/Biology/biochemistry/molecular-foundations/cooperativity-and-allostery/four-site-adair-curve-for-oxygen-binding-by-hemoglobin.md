# Four-site Adair curve for oxygen binding by hemoglobin

Hemoglobin binds up to four oxygen molecules, and its saturation as a function of the oxygen partial pressure $p$ is the four-site Adair curve $Y(p)=(a_1p+2a_2p^2+3a_3p^3+4a_4p^4)/\bigl(4(1+a_1p+a_2p^2+a_3p^3+a_4p^4)\bigr)$, with the half-saturation pressure $P_{50}$ the unique positive root of $2a_4p^4+a_3p^3-a_1p-2=0$.

**Setting.** Let hemoglobin have $N=4$ oxygen sites, with overall association constants $\beta_1,\dots,\beta_4\ge0$, $\beta_4>0$, for the dissolved oxygen concentration $x$, as for the [Adair binding polynomial](adair-binding-polynomial.md). Let the dissolved concentration be proportional to the partial pressure, $x=\alpha p$ with $\alpha>0$ the solubility coefficient of [Henry's law](../../../../Chemistry/solutions-and-aqueous-equilibria/henry-s-law/README.md), and put $a_i=\beta_i\alpha^i$, the overall association constants per unit partial pressure (units pressure$^{-i}$), with $a_0=1$. Saturation $Y$ is the mean number of bound oxygen molecules divided by four, at fixed pH, carbon dioxide tension, temperature and 2,3-bisphosphoglycerate (the constants $a_i$ depend on these).

**Statement.** For partial pressure $p\ge0$:

1. $$Y(p)=\frac{a_1p+2a_2p^2+3a_3p^3+4a_4p^4}{4\,\bigl(1+a_1p+a_2p^2+a_3p^3+a_4p^4\bigr)}.$$
2. $Y(0)=0$, $Y$ is strictly increasing on $p>0$, $0<Y<1$ there, and $Y\to1$ as $p\to\infty$.
3. There is exactly one $P_{50}>0$ with $Y(P_{50})=\tfrac12$, and it is the unique positive root of $2a_4p^4+a_3p^3-a_1p-2=0$.
4. The Hill slope of $Y$ against $p$ equals that against $x$, and is at most $4$.
5. If the sites are identical and independent, $a_i=\binom4i k^i$ for a site constant $k>0$ per unit pressure, then $Y=kp/(1+kp)$ and $P_{50}=1/k$; the curve is a rectangular hyperbola and the Hill slope is $1$.

## Context

Undergraduate to graduate biochemistry and respiratory physiology. This is the mechanistic counterpart, with four sites and the constants of Adair's equation, of the empirical curve on the [oxygen–hemoglobin dissociation curve](../../../physiology/respiration/oxygen-hemoglobin-dissociation-curve.md) page and of the phenomenological [Hill response](../../../systems-biology/enzyme-kinetics/goldbeter-koshland-ultrasensitivity/hill.md). It states the curve of a model; fitted values of the $a_i$ and of $P_{50}$ come from measurements and are not part of this page. The curve is sigmoid when the constants are cooperative; for the independent case it is not. The concerted [Monod–Wyman–Changeux model](mwc-concerted-allosteric-model.md) with $n=4$ sites gives a saturation function of the same form, with $\beta_i=\binom4i\bigl(K_R^{-i}+L\,K_T^{-i}\bigr)/(1+L)$ in the notation of that page, so its curve is a four-site Adair curve whose constants are fixed by the three parameters $L$, $K_R$ and $K_T$.

## Depends on

- [Adair binding polynomial and fractional saturation](adair-binding-polynomial.md)
- [Mean occupancy as a logarithmic derivative of the binding polynomial](mean-occupancy-as-logarithmic-derivative.md)
- [Hill slope as a ratio of occupancy variances](hill-slope-as-variance-ratio.md)

## Proof depends on

- [Adair binding polynomial and fractional saturation](adair-binding-polynomial.md)
- [Hill slope as a ratio of occupancy variances](hill-slope-as-variance-ratio.md)

## Expansion

Item 1 is the Adair fractional saturation $Y=\frac1N\sum_i i\beta_ix^i/P(x)$ with $N=4$ and $\beta_ix^i=a_ip^i$. For item 2, by the variance form, $dY/d\ln p=\operatorname{Var}(i)/4$ is positive when $p>0$, because the species $0$ and $4$ both have positive weight; $Y\to1$ because $\beta_4>0$. For item 3, $Y(p)=\tfrac12$ is equivalent to $a_1p+2a_2p^2+3a_3p^3+4a_4p^4=2(1+a_1p+a_2p^2+a_3p^3+a_4p^4)$, that is $-a_1p+a_3p^3+2a_4p^4-2=0$ (the $p^2$ terms cancel); existence and uniqueness of the positive root come from the strict monotonicity and the limits in item 2, and agree with Descartes' rule, since the coefficients $2a_4,a_3,-a_1,-2$ have one sign change. Item 4: $x=\alpha p$ gives $\ln x=\ln\alpha+\ln p$, so slopes in $\ln x$ and $\ln p$ coincide, and the bound is the [bound $n_H\le N$](hill-slope-as-variance-ratio.md). Item 5: $P(x)=(1+kp)^4$ and $Y=kp/(1+kp)$, as in the special case of the Adair page.

## Sources

- G. S. Adair, "The hemoglobin system. VI. The oxygen dissociation curve of hemoglobin", *Journal of Biological Chemistry* 63(2) (1925) 529–545, <https://doi.org/10.1016/S0021-9258(18)85018-9> (the four-constant equation for the oxygen saturation of hemoglobin).
- M. I. Stefan and N. Le Novère, "Cooperative binding", *PLoS Computational Biology* 9(6) (2013), e1003106, <https://doi.org/10.1371/journal.pcbi.1003106>, section "The Adair Equation" (fractional occupancy for four sites and for $n$ sites with combined association constants).
- A. V. Hill, "The possible effects of the aggregation of the molecules of haemoglobin on its dissociation curves", *Journal of Physiology* 40 (1910) iv–vii.
- E. E. Abali, S. D. Cline, D. S. Franklin and S. M. Viselli, *Lippincott Illustrated Reviews: Biochemistry*, 9th ed., Wolters Kluwer, 2025, Chapter 3, "Globular Proteins" (oxygen binding by hemoglobin and its sigmoid saturation curve).
- J. Monod, J. Wyman and J.-P. Changeux, "On the nature of allosteric transitions: a plausible model", *Journal of Molecular Biology* 12(1) (1965) 88–118, <https://doi.org/10.1016/S0022-2836(65)80285-6> (the concerted model, applied to oxygen binding by hemoglobin).
- D. L. Nelson and M. M. Cox, *Lehninger Principles of Biochemistry*, 8th ed., W. H. Freeman, 2021, Chapter 5, "Protein Function", Section 5.1, "Reversible Binding of a Protein to a Ligand: Oxygen-Binding Proteins" (hemoglobin binds oxygen cooperatively; cooperative binding described quantitatively; the concerted and sequential models).
- K. A. Dill and S. Bromberg, *Molecular Driving Forces*, 2nd ed., Garland Science, 2011, Chapter 29, "Bio & Nano Machines", section "Oxygen Binding to Hemoglobin Is a Cooperative Process", and Chapter 28, "Multi-site & Cooperative Ligand Binding" (binding polynomials and binding curves).
