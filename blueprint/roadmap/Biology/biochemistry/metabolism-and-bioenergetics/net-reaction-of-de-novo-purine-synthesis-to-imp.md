# Net reaction of de novo purine synthesis to IMP

Building one inosine monophosphate (IMP) from ribose 5-phosphate by the animal pathway takes five ATP, costing six ATP equivalents since one ATP is cleaved to AMP and pyrophosphate; the ring is assembled from two glutamine, one glycine, one aspartate, one carbon dioxide and two formyl groups of 10-formyltetrahydrofolate.

**Setting.** As for the [net reaction of glycolysis](net-reaction-of-glycolysis.md): biochemical reactants at specified pH, written without hydrogen ions or charge, compartments merged. Carbon dioxide denotes $\mathrm{CO_2}$(aq); the folate carriers are 10-formyltetrahydrofolate (fTHF) and tetrahydrofolate (THF); PRPP is 5-phospho-$\alpha$-D-ribose 1-diphosphate. The source of the ribose 5-phosphate, the fates of the products and the conversion of IMP to AMP or GMP are outside the boundary. Costs are in ATP equivalents as the sources count them ([ATP-equivalent bookkeeping](atp-equivalent-count-of-a-reaction.md)): ATP to ADP costs one, ATP to AMP costs two, and pyrophosphate hydrolysis costs nothing. Each listed step is the reaction printed by the IUBMB enzyme list, read in the direction of the pathway.

| Step | Enzyme | Reaction |
| --- | --- | --- |
| 1 | ribose-phosphate diphosphokinase (EC 2.7.6.1) | ribose 5-phosphate $+$ ATP $\to$ PRPP $+$ AMP |
| 2 | amidophosphoribosyltransferase (EC 2.4.2.14) | PRPP $+$ glutamine $+\ \mathrm{H_2O}\to$ 5-phosphoribosylamine $+\ \mathrm{PP_i}+$ glutamate |
| 3 | phosphoribosylamine–glycine ligase (EC 6.3.4.13) | 5-phosphoribosylamine $+$ glycine $+$ ATP $\to$ glycinamide ribonucleotide $+$ ADP $+\ \mathrm P_{\mathrm i}$ |
| 4 | phosphoribosylglycinamide formyltransferase (EC 2.1.2.2) | glycinamide ribonucleotide $+$ fTHF $\to$ formylglycinamide ribonucleotide $+$ THF |
| 5 | phosphoribosylformylglycinamidine synthase (EC 6.3.5.3) | formylglycinamide ribonucleotide $+$ glutamine $+$ ATP $+\ \mathrm{H_2O}\to$ formylglycinamidine ribonucleotide $+$ glutamate $+$ ADP $+\ \mathrm P_{\mathrm i}$ |
| 6 | phosphoribosylformylglycinamidine cyclo-ligase (EC 6.3.3.1) | formylglycinamidine ribonucleotide $+$ ATP $\to$ 5-aminoimidazole ribonucleotide $+$ ADP $+\ \mathrm P_{\mathrm i}$ |
| 7 | phosphoribosylaminoimidazole carboxylase (EC 4.1.1.21) | 5-aminoimidazole ribonucleotide $+\ \mathrm{CO_2}\to$ 5-aminoimidazole-4-carboxylate ribonucleotide |
| 8 | phosphoribosylaminoimidazolesuccinocarboxamide synthase (EC 6.3.2.6) | 5-aminoimidazole-4-carboxylate ribonucleotide $+$ aspartate $+$ ATP $\to$ succinocarboxamide ribonucleotide $+$ ADP $+\ \mathrm P_{\mathrm i}$ |
| 9 | adenylosuccinate lyase (EC 4.3.2.2) | succinocarboxamide ribonucleotide $\to$ 5-aminoimidazole-4-carboxamide ribonucleotide $+$ fumarate |
| 10 | phosphoribosylaminoimidazolecarboxamide formyltransferase (EC 2.1.2.3) | 5-aminoimidazole-4-carboxamide ribonucleotide $+$ fTHF $\to$ 5-formamidoimidazole-4-carboxamide ribonucleotide $+$ THF |
| 11 | IMP cyclohydrolase (EC 3.5.4.10) | 5-formamidoimidazole-4-carboxamide ribonucleotide $\to$ IMP $+\ \mathrm{H_2O}$ |

**Statement.** The sum of steps 1–11 is

$$
\text{ribose 5-phosphate}+5\,\mathrm{ATP}+2\,\text{glutamine}+\text{glycine}+\text{aspartate}+\mathrm{CO_2}+2\,\mathrm{fTHF}+\mathrm{H_2O}\longrightarrow\mathrm{IMP}+\mathrm{AMP}+4\,\mathrm{ADP}+4\,\mathrm P_{\mathrm i}+\mathrm{PP_i}+2\,\text{glutamate}+\text{fumarate}+2\,\mathrm{THF}.
$$

1. Five ATP are consumed: one at step 1, converted to AMP, and four at steps 3, 5, 6 and 8, converted to ADP. The cost is $2+4\cdot1=6$ ATP equivalents. Hydrolysis of the pyrophosphate, $\mathrm{PP_i}+\mathrm{H_2O}\to2\,\mathrm P_{\mathrm i}$, costs nothing, so the count is six with or without it in the boundary.
2. The two formyl groups come from fTHF (steps 4 and 10) and leave as THF, so the folate carrier is regenerated and the two fTHF appear on the left and the two THF on the right of the net reaction.
3. The atoms of IMP come from the named reactants as the sources describe: the ribose phosphate from ribose 5-phosphate through PRPP; the ring carbon C6 from carbon dioxide; C4, C5 and N7 from glycine; N3 and N9 from the amide groups of the two glutamine; N1 from the amino group of aspartate, whose carbon skeleton leaves as fumarate; and C2 and C8 from the two formyl groups.

## Depends on

- [Apparent equilibrium constant and transformed reaction Gibbs energy](../../../Chemistry/chemical-thermodynamics/biochemical-transformed-thermodynamics/apparent-equilibrium-constant.md)
- [Balanced reaction for a composition matrix](../../../Chemistry/amounts-and-stoichiometry/balanced-reactions-and-stoichiometric-conservati/is-balanced.md)

## Proof depends on

- [Apparent equilibrium constant and transformed reaction Gibbs energy](../../../Chemistry/chemical-thermodynamics/biochemical-transformed-thermodynamics/apparent-equilibrium-constant.md)
- [Balanced reaction for a composition matrix](../../../Chemistry/amounts-and-stoichiometry/balanced-reactions-and-stoichiometric-conservati/is-balanced.md)

## Expansion

*Source status.* Every step is the reaction printed by the IUBMB enzyme list under the cited EC number; for step 7 the list prints the decarboxylation of the carboxylate, which is read here in the carboxylation direction of the pathway, and for steps 2 and 11 the list prints the reverse of the direction used here. The sum is the ordinary sum of the listed steps, computed here; the atom origins in part 3 follow the cited textbook account, not the reaction vectors, which do not determine them.

*Vector sum.* The ten intermediates, PRPP, 5-phosphoribosylamine and the eight ribonucleotides from glycinamide ribonucleotide to 5-formamidoimidazole-4-carboxamide ribonucleotide, each formed once and used once, cancel; the sum fixes every coefficient. The cost counts one AMP and four ADP, $2\cdot1+4\cdot1=6$.

*Consistency check.* Each step balances in C, N, O and P with the reference formulas of the listed species (hydrogen is not tracked and the charge condition of the apparent equilibrium constant has not been separately verified for these steps).

## Sources

- Nomenclature Committee of the International Union of Biochemistry and Molecular Biology, *Enzyme Nomenclature*, web edition by G. P. Moss, Queen Mary University of London, <https://iubmb.qmul.ac.uk/enzyme/>: EC 2.7.6.1 (ATP $+$ D-ribose 5-phosphate $=$ AMP $+$ PRPP); EC 2.4.2.14 (5-phospho-$\beta$-D-ribosylamine $+$ diphosphate $+$ L-glutamate $=$ L-glutamine $+$ PRPP $+\ \mathrm{H_2O}$); EC 6.3.4.13; EC 2.1.2.2; EC 6.3.5.3; EC 6.3.3.1; EC 4.1.1.21; EC 6.3.2.6; EC 4.3.2.2; EC 2.1.2.3; EC 3.5.4.10.
- E. E. Abali, S. D. Cline, D. S. Franklin and S. M. Viselli, *Lippincott Illustrated Reviews: Biochemistry*, 9th ed., Wolters Kluwer, 2025, Chapter 22, "Nucleotide Metabolism" (de novo purine synthesis from PRPP to IMP, and the sources of the atoms of the purine ring).
- D. L. Nelson and M. M. Cox, *Lehninger Principles of Biochemistry*, 8th ed., W. H. Freeman, 2021, Chapter 22, "Biosynthesis of Amino Acids, Nucleotides, and Related Molecules", the section on nucleotide biosynthesis (the de novo purine pathway and its ATP-consuming steps).
- J. M. Buchanan and S. C. Hartman, "Enzymic reactions in the synthesis of the purines", *Advances in Enzymology* 21 (1959) 199–261, <https://doi.org/10.1002/9780470122662.ch5> (the reactions of de novo purine synthesis from phosphoribosyl pyrophosphate to inosinic acid).
