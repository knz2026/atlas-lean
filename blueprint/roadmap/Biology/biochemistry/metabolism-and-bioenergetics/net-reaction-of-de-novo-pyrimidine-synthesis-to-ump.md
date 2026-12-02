# Net reaction of de novo pyrimidine synthesis to UMP

Building one uridine monophosphate (UMP) from ribose 5-phosphate by the animal pathway takes three ATP, costing four ATP equivalents since one ATP is cleaved to AMP and pyrophosphate; the ring is assembled from bicarbonate, the amide nitrogen of glutamine and aspartate, and one quinone is reduced to a quinol.

**Setting.** As for the [net reaction of glycolysis](net-reaction-of-glycolysis.md): biochemical reactants at specified pH, written without hydrogen ions or charge, compartments merged, so the location of each enzyme in the cell contributes no net reaction. Bicarbonate denotes the reactant whose species are carbonic acid, hydrogen carbonate and carbonate; carbon dioxide denotes $\mathrm{CO_2}$(aq) alone; Q and $\mathrm{QH_2}$ stand for the quinone and quinol of the dihydroorotate dehydrogenase reaction, whose identity is outside the boundary; PRPP is 5-phospho-$\alpha$-D-ribose 1-diphosphate. The source of ribose 5-phosphate, the regeneration of $\mathrm{QH_2}$ and the conversion of UMP to other pyrimidine nucleotides are outside the boundary. Costs are in ATP equivalents as the sources count them ([ATP-equivalent bookkeeping](atp-equivalent-count-of-a-reaction.md)): ATP to ADP costs one, ATP to AMP costs two, and pyrophosphate hydrolysis costs nothing. Each listed step is the reaction printed by the IUBMB enzyme list, read in the direction of the pathway.

| Step | Enzyme | Reaction |
| --- | --- | --- |
| 1 | carbamoyl-phosphate synthase (glutamine-hydrolysing) (EC 6.3.5.5) | glutamine $+$ bicarbonate $+\ 2\,\mathrm{ATP}+\mathrm{H_2O}\to$ carbamoyl phosphate $+$ glutamate $+\ 2\,\mathrm{ADP}+\mathrm P_{\mathrm i}$ |
| 2 | aspartate carbamoyltransferase (EC 2.1.3.2) | carbamoyl phosphate $+$ aspartate $\to$ $N$-carbamoylaspartate $+\ \mathrm P_{\mathrm i}$ |
| 3 | dihydroorotase (EC 3.5.2.3) | $N$-carbamoylaspartate $\to$ dihydroorotate $+\ \mathrm{H_2O}$ |
| 4 | dihydroorotate dehydrogenase (quinone) (EC 1.3.5.2) | dihydroorotate $+$ Q $\to$ orotate $+\ \mathrm{QH_2}$ |
| 5 | ribose-phosphate diphosphokinase (EC 2.7.6.1) | ribose 5-phosphate $+$ ATP $\to$ PRPP $+$ AMP |
| 6 | orotate phosphoribosyltransferase (EC 2.4.2.10) | orotate $+$ PRPP $\to$ orotidine 5′-phosphate $+\ \mathrm{PP_i}$ |
| 7 | orotidine-5′-phosphate decarboxylase (EC 4.1.1.23) | orotidine 5′-phosphate $\to$ UMP $+\ \mathrm{CO_2}$ |

**Statement.** The sum of steps 1–7 is

$$
\text{glutamine}+\text{bicarbonate}+\text{aspartate}+\text{ribose 5-phosphate}+3\,\mathrm{ATP}+\mathrm Q\longrightarrow\mathrm{UMP}+\text{glutamate}+\mathrm{CO_2}+2\,\mathrm{ADP}+\mathrm{AMP}+2\,\mathrm P_{\mathrm i}+\mathrm{PP_i}+\mathrm{QH_2}.
$$

1. Three ATP are consumed: two at step 1, converted to ADP, and one at step 5, converted to AMP. The cost is $2\cdot1+2=4$ ATP equivalents, of which two are spent on the carbamoyl phosphate and two on activating the ribose phosphate. Hydrolysis of the pyrophosphate costs nothing, so the count is four with or without it in the boundary.
2. The water consumed at step 1 and the water released at step 3 cancel.
3. The atoms of the pyrimidine ring come from the named reactants as the sources describe: C2 from bicarbonate and N3 from the amide nitrogen of glutamine, both through carbamoyl phosphate; N1 and C4, C5, C6 from aspartate. The carbon dioxide released at step 7 is the carboxyl carbon that orotate carries from aspartate, not the carbon taken up as bicarbonate at step 1, so the net reaction takes up bicarbonate and releases carbon dioxide although the two are different carbon atoms.

## Depends on

- [Apparent equilibrium constant and transformed reaction Gibbs energy](../../../Chemistry/chemical-thermodynamics/biochemical-transformed-thermodynamics/apparent-equilibrium-constant.md)
- [Balanced reaction for a composition matrix](../../../Chemistry/amounts-and-stoichiometry/balanced-reactions-and-stoichiometric-conservati/is-balanced.md)

## Proof depends on

- [Apparent equilibrium constant and transformed reaction Gibbs energy](../../../Chemistry/chemical-thermodynamics/biochemical-transformed-thermodynamics/apparent-equilibrium-constant.md)
- [Balanced reaction for a composition matrix](../../../Chemistry/amounts-and-stoichiometry/balanced-reactions-and-stoichiometric-conservati/is-balanced.md)

## Expansion

*Source status.* Every step is the reaction printed by the IUBMB enzyme list under the cited EC number; steps 3 and 6 are printed there in the reverse direction to the one used here, and step 4 is printed with a generic quinone and quinol. The sum is the ordinary sum of the listed steps, computed here; the atom origins in part 3 follow the cited textbook account, not the reaction vectors, which do not determine them.

*Vector sum.* Carbamoyl phosphate, $N$-carbamoylaspartate, dihydroorotate, orotate, PRPP and orotidine 5′-phosphate, each formed once and used once, cancel; the sum fixes every coefficient. The cost counts two ADP and one AMP, $2\cdot1+2=4$.

*Consistency check.* Each step balances in C, N, O and P with the reference formulas of the listed species (hydrogen is not tracked, and the charge condition of the apparent equilibrium constant has not been separately verified for these steps).

## Sources

- Nomenclature Committee of the International Union of Biochemistry and Molecular Biology, *Enzyme Nomenclature*, web edition by G. P. Moss, Queen Mary University of London, <https://iubmb.qmul.ac.uk/enzyme/>: EC 6.3.5.5 (2 ATP $+$ L-glutamine $+$ hydrogencarbonate $+\ \mathrm{H_2O}=$ 2 ADP $+$ phosphate $+$ L-glutamate $+$ carbamoyl phosphate); EC 2.1.3.2 (carbamoyl phosphate $+$ L-aspartate $=$ phosphate $+$ $N$-carbamoyl-L-aspartate); EC 3.5.2.3 ((S)-dihydroorotate $+\ \mathrm{H_2O}=$ $N$-carbamoyl-L-aspartate); EC 1.3.5.2 ((S)-dihydroorotate $+$ a quinone $=$ orotate $+$ a quinol); EC 2.7.6.1; EC 2.4.2.10 (orotidine 5′-phosphate $+$ diphosphate $=$ orotate $+$ PRPP); EC 4.1.1.23 (orotidine 5′-phosphate $=$ UMP $+\ \mathrm{CO_2}$).
- E. E. Abali, S. D. Cline, D. S. Franklin and S. M. Viselli, *Lippincott Illustrated Reviews: Biochemistry*, 9th ed., Wolters Kluwer, 2025, Chapter 22, "Nucleotide Metabolism" (de novo pyrimidine synthesis from carbamoyl phosphate to UMP, and the sources of the atoms of the pyrimidine ring).
- D. L. Nelson and M. M. Cox, *Lehninger Principles of Biochemistry*, 8th ed., W. H. Freeman, 2021, Chapter 22, "Biosynthesis of Amino Acids, Nucleotides, and Related Molecules", the section on nucleotide biosynthesis (the de novo pyrimidine pathway, its ATP-consuming steps and the origin of the ring atoms).
- I. Lieberman and A. Kornberg, "Enzymic synthesis and breakdown of a pyrimidine, orotic acid", *Biochimica et Biophysica Acta* 12(1–2) (1953) 223–234, <https://doi.org/10.1016/0006-3002(53)90141-3>.
- I. Lieberman, A. Kornberg and E. S. Simms, "Enzymatic synthesis of pyrimidine nucleotides; orotidine-5′-phosphate and uridine-5′-phosphate", *Journal of Biological Chemistry* 215(1) (1955) 403–451 (the formation of orotidine 5′-phosphate and uridine 5′-phosphate from orotic acid).
