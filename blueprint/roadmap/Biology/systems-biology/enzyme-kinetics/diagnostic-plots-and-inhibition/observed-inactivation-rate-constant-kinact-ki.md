# Observed inactivation rate constant and kinact/KI

With the inhibitor in excess, the observed inactivation rate constant is $k_{\mathrm{obs}}=k_{\mathrm{inact}}\,i/(K_I+i)$: it rises with the inhibitor concentration $i$ along a saturating curve, reaches half of $k_{\mathrm{inact}}$ at $i=K_I$, and is $(k_{\mathrm{inact}}/K_I)\,i$ at low $i$.

**Setting.** Take the [two-step irreversible inhibition scheme](two-step-irreversible-inhibition-scheme.md) with $k_1,k_{\mathrm{inact}},i>0$ and $k_{-1}\ge0$, starting from free enzyme, $e(0)=e_T$ and $y(0)=z(0)=0$, with residual activity $\rho(t)=(e(t)+y(t))/e_T$. Put $\alpha=k_1i$ and define

$$k_{\mathrm{obs}}(i)=\frac{\alpha\,k_{\mathrm{inact}}}{\alpha+k_{-1}+k_{\mathrm{inact}}}=\frac{k_{\mathrm{inact}}\,i}{K_I+i}.$$

**Statement.**

1. $\rho(t)$ is a sum of two decaying exponentials $c_1e^{-\lambda_1t}+c_2e^{-\lambda_2t}$ with $c_1+c_2=1$, where $0<\lambda_1\le\lambda_2$ are the roots of $\lambda^2-(\alpha+k_{-1}+k_{\mathrm{inact}})\lambda+\alpha k_{\mathrm{inact}}=0$, and $\rho(t)\to0$.
2. $\displaystyle\int_0^\infty\rho(t)\,dt=\frac1{k_{\mathrm{obs}}}=\frac1{\lambda_1}+\frac1{\lambda_2}$. Hence $\tfrac12\lambda_1\le k_{\mathrm{obs}}<\lambda_1$, and $k_{\mathrm{obs}}/\lambda_1\to1$ as $\lambda_2/\lambda_1\to\infty$: $k_{\mathrm{obs}}$ is the rate constant of the single exponential $e^{-k_{\mathrm{obs}}t}$ that has the same area under it as $\rho$, and it approximates the slow rate when the two time scales are well separated.
3. As a function of $i\ge0$, $k_{\mathrm{obs}}$ is strictly increasing and concave, with $k_{\mathrm{obs}}(0)=0$, $k_{\mathrm{obs}}<k_{\mathrm{inact}}$, $k_{\mathrm{obs}}\to k_{\mathrm{inact}}$ as $i\to\infty$, $k_{\mathrm{obs}}(K_I)=k_{\mathrm{inact}}/2$, and $k_{\mathrm{obs}}(i)/i\to k_{\mathrm{inact}}/K_I$ as $i\to0$. Moreover $1/k_{\mathrm{obs}}=1/k_{\mathrm{inact}}+K_I/(k_{\mathrm{inact}}\,i)$, a straight line in $1/i$ with intercept $1/k_{\mathrm{inact}}$ and slope $K_I/k_{\mathrm{inact}}$.
4. The half-life of the single exponential $e^{-k_{\mathrm{obs}}t}$ is $\ln2/k_{\mathrm{obs}}$. The efficiency satisfies $k_{\mathrm{inact}}/K_I=k_1k_{\mathrm{inact}}/(k_{-1}+k_{\mathrm{inact}})\le k_1$.

## Context

Undergraduate to graduate enzymology and pharmacology. The straight-line form in item 3 is the Kitz–Wilson plot, from which $k_{\mathrm{inact}}$ and $K_I$ are read; $k_{\mathrm{inact}}/K_I$ is the usual single measure of the efficiency of a covalent inhibitor. The textbook shortcut that residual activity decays as $e^{-k_{\mathrm{obs}}t}$ holds only approximately: exactly, $\rho$ is bi-exponential (item 1), and the shortcut is accurate when the preliminary complex equilibrates fast compared with inactivation (the quasi-steady-state approximation for $\mathrm{EI}$). Substrate in the assay, depletion of inhibitor and slow-binding reversible inhibition change the picture and are outside this page.

## Depends on

- [Two-step irreversible inhibition scheme](two-step-irreversible-inhibition-scheme.md)

## Proof depends on

- [Two-step irreversible inhibition scheme](two-step-irreversible-inhibition-scheme.md)

## Expansion

For $(e,y)$ the linear system has matrix $\begin{pmatrix}-\alpha&k_{-1}\\ \alpha&-(k_{-1}+k_{\mathrm{inact}})\end{pmatrix}$ with trace $-(\alpha+k_{-1}+k_{\mathrm{inact}})$ and determinant $\alpha k_{\mathrm{inact}}>0$. The discriminant of the characteristic polynomial is $(\alpha+k_{-1}+k_{\mathrm{inact}})^2-4\alpha k_{\mathrm{inact}}\ge(\alpha+k_{\mathrm{inact}})^2-4\alpha k_{\mathrm{inact}}=(\alpha-k_{\mathrm{inact}})^2\ge0$, so the roots are real; their sum and product are positive, so both are positive. Since $\rho=(e+y)/e_T$ is a combination of the two modes with $\rho(0)=1$ and $\rho$ is bounded, item 1 follows (a double root gives a polynomial factor, a limiting case of the same statement).

For item 2, integrate the equations for $e$ and $y$ from $0$ to $\infty$ with $E=\int e/e_T$ and $Y=\int y/e_T$, using that $e,y\to0$: $0-0=\alpha E-(k_{-1}+k_{\mathrm{inact}})Y$ and $0-1=-\alpha E+k_{-1}Y$. Adding gives $k_{\mathrm{inact}}Y=1$, so $Y=1/k_{\mathrm{inact}}$ and $E=(k_{-1}+k_{\mathrm{inact}})/(\alpha k_{\mathrm{inact}})$, and $E+Y=(\alpha+k_{-1}+k_{\mathrm{inact}})/(\alpha k_{\mathrm{inact}})=1/k_{\mathrm{obs}}$. The sum and product of the roots give $1/k_{\mathrm{obs}}=(\lambda_1+\lambda_2)/(\lambda_1\lambda_2)=1/\lambda_1+1/\lambda_2$, and $1/\lambda_1<1/\lambda_1+1/\lambda_2\le2/\lambda_1$ gives the bounds. For item 3, $k_{\mathrm{obs}}=k_{\mathrm{inact}}\,i/(K_I+i)$ because $\alpha+k_{-1}+k_{\mathrm{inact}}=k_1(i+K_I)$; the properties are those of $i\mapsto i/(K_I+i)$, and $1/k_{\mathrm{obs}}=(K_I+i)/(k_{\mathrm{inact}}i)$. Item 4 is the half-life of a first-order decay, [$\ln2/k$](../../../../Chemistry/chemical-kinetics/rate-laws/first-order-sol-half-life.md), and $k_{\mathrm{inact}}/(k_{-1}+k_{\mathrm{inact}})\le1$.

## Sources

- R. Kitz and I. B. Wilson, "Esters of methanesulfonic acid as irreversible inhibitors of acetylcholinesterase", *Journal of Biological Chemistry* 237(10) (1962) 3245–3249, <https://doi.org/10.1016/S0021-9258(18)50153-8> (observed first-order rate of inactivation as a saturating function of inhibitor concentration, and its reciprocal plot).
- R. A. Copeland, *Evaluation of Enzyme Inhibitors in Drug Discovery: A Guide for Medicinal Chemists and Pharmacologists*, 2nd ed., Wiley, 2013, Chapter 9, "Irreversible Enzyme Inactivators", Section 9.1, "Kinetic Evaluation of Irreversible Enzyme Inactivators" (the two-step scheme, $k_{\mathrm{inact}}$, $K_I$ and $k_{\mathrm{obs}}$).
- R. B. Silverman, *Mechanism-Based Enzyme Inactivation: Chemistry and Enzymology*, vols. I and II, CRC Press, Boca Raton, 1988.
