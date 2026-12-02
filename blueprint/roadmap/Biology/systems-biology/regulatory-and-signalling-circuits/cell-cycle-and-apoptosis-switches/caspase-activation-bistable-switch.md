# Caspase activation as a bistable switch

This node covers the commitment of a cell to death-receptor-induced apoptosis as a bistable switch of caspase activation: a "life" state that resists small activating signals, and a "death" state that, past a threshold, the cell enters irreversibly. It is a modelling literature, not a single mathematical statement; its breakdown into statements is described under Expansion.

**What the sources establish.** Eissing and colleagues translated the death-receptor-activated caspase cascade into a mathematical model and reduced it to the core of the apoptotic machinery so that analytical methods apply. Using parameter values from the literature, the model has an unstable status of survival, which indicates the need for further control. They then tested one additional regulatory mechanism at the level of initiator-caspase activation and show that the resulting system displays desired characteristics such as bistability. Their results also reconcile the fast kinetics of caspase-3 activation seen in single cells with the much slower kinetics seen in cell populations. The conclusions concern the model; its parameter values come from the literature the source cites, and no claim about a particular cell type follows.

## Depends on

None.

## Proof depends on

None.

## Expansion

A source-faithful breakdown separates the mathematics of the stated model from the biology:

1. A definition of the reduced caspase model of Eissing and colleagues, with its species, reactions, mass-action equations and conservation laws as the source states them.
2. For that model, a statement of its steady states and their stability: the number of positive steady states, their stability for the literature parameters, and, for the extended model, the parameter region of bistability. Each is a statement about the model's equations and needs the source's equations.
3. The general fact that bistability requires at least one further steady state, and an unstable one between two stable ones when the state space is one-dimensional, only on a page that states its hypotheses.
4. Rate constants as parameters with their sources, never as derived values.

No result belongs here for a particular tissue or for therapy.

## Sources

- T. Eissing, H. Conzelmann, E. D. Gilles, F. Allgöwer, E. Bullinger and P. Scheurich, "Bistability analyses of a caspase activation model for receptor-induced apoptosis", *Journal of Biological Chemistry* 279(35) (2004) 36892–36897, <https://doi.org/10.1074/jbc.M404893200> (the reduced model, the unstable survival state under literature parameters, the added regulatory mechanism and its bistability, and the single-cell versus population kinetics).
- N. Chandar and S. Viselli, *Lippincott Illustrated Reviews: Cell and Molecular Biology*, 3rd ed., Wolters Kluwer, Chapter 23, "Cell Death" (apoptosis and its caspase cascade; background only).
