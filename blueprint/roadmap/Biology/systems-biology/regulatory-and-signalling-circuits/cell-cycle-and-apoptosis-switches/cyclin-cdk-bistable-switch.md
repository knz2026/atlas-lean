# Cyclin–CDK bistable switch in the cell cycle

This node covers the proposal that entry into mitosis is a bistable switch of the cyclin B–Cdc2 (CDK1) kinase, with different thresholds for entering and for leaving mitosis (hysteresis). It is an experimental and modelling literature, not a single mathematical statement; its breakdown into statements is described under Expansion.

**What the sources establish.** In the early embryonic cell cycle, cyclin B–Cdc2 acts as an oscillator with a negative feedback loop (active Cdc2 activates the anaphase-promoting complex, which degrades cyclin) and with positive feedback: active cyclin B–Cdc2 stimulates its activator Cdc25 and inactivates its inhibitors Wee1 and Myt1. Pomerening, Sontag and Ferrell examined whether Cdc2 activation is bistable: they report that the response of Cdc2 to non-degradable cyclin B, whose concentration is therefore fixed, is temporally abrupt and switch-like, and that Cdc2 activation shows hysteresis. Sha and colleagues tested three predictions of the Novák–Tyson model of cell-cycle progression in frog egg extracts and report that all three held: the least cyclin B that drives an interphase extract into mitosis is distinctly higher than the least that holds a mitotic extract in mitosis (hysteresis); unreplicated DNA raises the cyclin threshold for Cdc2 activation, so that a checkpoint enlarges the hysteresis loop; and the rate of Cdc2 activation slows down markedly at cyclin B concentrations just above the activation threshold. Tyson and Novák present a model of the antagonism between cyclin-dependent kinases and the anaphase-promoting complex in which progress through the cell cycle consists of irreversible transitions, Start and Finish, between two stable states, G1 and S-G2-M. The thresholds are measured in extracts and are not general constants.

## Depends on

None.

## Proof depends on

None.

## Expansion

A source-faithful breakdown separates the mathematics of a stated model from the experiments:

1. A definition of a specific published model, such as the Novák–Tyson model of Cdc2 regulation with Wee1 and Cdc25 feedback or the reduced Tyson–Novák cell-cycle model, with its variables, equations and parameter domains as the source states them.
2. For that model, a statement of the bifurcation structure: the number and stability of steady states as the cyclin level varies, the two cyclin levels at which the number of stable states changes, and the hysteresis interval between them. These are statements about the model's equations, and each needs the source's equations, not a plausible reconstruction.
3. A separate statement of how a checkpoint, as modelled by the source, moves a threshold.
4. Measured thresholds as parameters with their source and system, never as derived values.

The reduction of such a model to a one-variable positive-feedback switch is a second step that belongs to a page only when a source states it.

## Sources

- J. R. Pomerening, E. D. Sontag and J. E. Ferrell Jr, "Building a cell cycle oscillator: hysteresis and bistability in the activation of Cdc2", *Nature Cell Biology* 5(4) (2003) 346–351, <https://doi.org/10.1038/ncb954> (positive feedback of active Cdc2–cyclin B on Cdc25, Wee1 and Myt1; abrupt, switch-like Cdc2 activation and hysteresis).
- W. Sha, J. Moore, K. Chen, A. D. Lassaletta, C.-S. Yi, J. J. Tyson and J. C. Sible, "Hysteresis drives cell-cycle transitions in *Xenopus laevis* egg extracts", *Proceedings of the National Academy of Sciences of the USA* 100(3) (2003) 975–980, <https://doi.org/10.1073/pnas.0235349100> (the three predictions of the Novák–Tyson model tested in egg extracts: a higher cyclin B threshold for entering than for staying in mitosis, a raised threshold with unreplicated DNA, and slowing down near the threshold).
- J. J. Tyson and B. Novák, "Regulation of the eukaryotic cell cycle: molecular antagonism, hysteresis, and irreversible transitions", *Journal of Theoretical Biology* 210(2) (2001) 249–263, <https://doi.org/10.1006/jtbi.2001.2293> (the antagonism of cyclin-dependent kinases and the anaphase-promoting complex; Start and Finish as irreversible transitions between the stable states G1 and S-G2-M).
- B. Novák and J. J. Tyson, "Numerical analysis of a comprehensive model of M-phase control in *Xenopus* oocyte extracts and intact embryos", *Journal of Cell Science* 106(4) (1993) 1153–1168, <https://doi.org/10.1242/jcs.106.4.1153>.
- N. Chandar and S. Viselli, *Lippincott Illustrated Reviews: Cell and Molecular Biology*, 3rd ed., Wolters Kluwer, Chapter 21, "Regulation of the Cell Cycle" (cyclins, cyclin-dependent kinases and checkpoints; background only).
