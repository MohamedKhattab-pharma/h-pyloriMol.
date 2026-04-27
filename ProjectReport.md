### Project Report: Engineering Escherichia coli for Anti-Helicobacter pylori Activity
**Introduction**
Helicobacter pylori is a gastric pathogen responsible for chronic gastritis, ulcers, and increased gastric-cancer risk. Engineered microbes are increasingly explored as tools to reduce pathogen load through competitive inhibition, antimicrobial molecule production, or immune modulation. The uploaded literature explains that probiotics can interfere with H. pylori via direct antagonism, co-aggregation, and reduction of inflammation 
This project report outlines the design of an engineered E. coli strain expressing a user-supplied insert sequence using regulatory elements provided in the uploaded files.
**Background**
The human gut microbiota is a structured community of bacteria, archaea, fungi, and viruses that influence digestion, immunity, and pathogen resistance 
Probiotic organisms exert benefits through mechanisms including competitive exclusion, production of acids or bacteriocins, immune modulation, and interference with pathogen adhesion or virulence factor expression 
Some strains, such as Limosilactobacillus reuteri DSM 17648, can bind H. pylori and reduce its ability to attach to gastric tissue through co-aggregation, demonstrating that microbe–microbe binding can reduce colonization pressure 
These mechanisms justify exploring engineered E. coli as a delivery platform for anti-H. pylori functions.
**System Used**
Elements of System Included
•	Strong RBS (AAAGGAGG) or (AGAGGAG)-reported as a strong ribosome-binding site for L. lactis and E. Coli
•	pH-Inducible Promoter (TTCAGCTAAAAAATACTTTCGTAGAGTAATAACCATTCGGTCGTGTAAACAACAAATATAAATTTTCGTTTGTATCTTTTCGTTTGTATCTTTTCACTTTTGAACTAAAGTTCTTAGATTACTTATTTTATATATTTTTAGAAAAATAA)
•	Secretion Tag allows proteins to be packaged and secreted “YebF” (ATGAAAAAAAGAGGGGCGTTTTTAGGGCTGTTGTTGGTTTCTGCCTGCGCATCAGTTTTCGCTGCCAATAATGAAACCAGCAAGTCGGTCACTTTCCCAAAGTGTGAAGGTCTGGATGCTGCCGGAATTGCCGCGAGCGTAAAACGTGATTACCAACAAAATCGCGTGGCGCGCTGGGCTGATGATCAAAAAATTGTCGGTCAGGCCGACCCCGTGGCATGGGTCAGTTTGCAGGACATTCAGGGGAAAGATGATAAATGGTCAGTACCGCTAACCGTGCGTGGTAAAAGTGCCGATATTCATTACCAGGTCAGCGTGGACTGCAAAGCGGGAATGGCGGAATATCAGCGGCGTTAA)

•	Target Protein “MM1” acting on VacA
(ATGCAGAAAATGACCGATCAGGTGAACTATCAGGCGATGAAACTGACCCTGCTGCAAAAA)
•	Linker “Strong Linker in both E. coli and L.lactis” (GGTGGTGGCTCTGGCGGTGGCAGC)
•	Antimicrobial Protein “CRAMP” ( GGAATTCTGGGTCGTAAAGGTTTCCTGAAAAAAGCGGGTGTTGTTGCGCTGGTGTATGGTATTCTGGCGCTGATTGCGGAAAAAATCAAAAAA)
•	Terminator “BBa_B0015” proven effective in E.Coli transformation
(CCAGGCATCAAATAAAACGAAAGGCTCAGTCGAAAGACTGGGCCTTTCGTTTTATCTGTTGTTTGTCGGTGAACGCTCTCTACTAGAGTCACACTGGCTCACCTTCGGGTGGGCCTTTCTGCGTTTATA)
•	Plasmid Used (pSB1C3)

Graphical Representation of System: [Pasr] -> [RBS] -> [YebF] -> [MM1] -> [Linker] -> [CRAMP] -> [Terminator]
Full System Sequence used in practical portion (proof-checked and optimized “some codons were added to prevent each protein from sticking together during transformation”)
TTCAGCTAAAAAATACTTTCGTAGAGTAATAACCATTCGGTCGTGTAAACAACAAATATAAATTTTCGTTTGTATCTTTTCGTTTGTATCTTTTCACTTTTGAACTAAAGTTCTTAGATTACTTATTTTATATATTTTTAGAAAAATAAAAAGAGGAGAAATGAAAAAAAGAGGGGCGTTTTTAGGGCTGTTGTTGGTTTCTGCCTGCGCATCAGTTTTCGCTGCCAATAATGAAACCAGCAAGTCGGTCACTTTCCCAAAGTGTGAAGGTCTGGATGCTGCCGGAATTGCCGCGAGCGTAAAACGTGATTACCAACAAAATCGCGTGGCGCGCTGGGCTGATGATCAAAAAATTGTCGGTCAGGCCGACCCCGTGGCATGGGTCAGTTTGCAGGACATTCAGGGGAAAGATGATAAATGGTCAGTACCGCTAACCGTGCGTGGTAAAAGTGCCGATATTCATTACCAGGTCAGCGTGGACTGCAAAGCGGGAATGGCGGAATATCAGCGGCGTTAATGCAGAAAATGACCGATCAGGTGAACTATCAGGCGATGAAACTGACCCTGCTGCAAAAAGGTGGTGGCTCTGGCGGTGGCAGCGGAATTCTGGGTCGTAAAGGTTTCCTGAAAAAAGCGGGTGTTGTTGCGCTGGTGTATGGTATTCTGGCGCTGATTGCGGAAAAAATCAAAAAACCAGGCATCAAATAAAACGAAAGGCTCAGTCGAAAGACTGGGCCTTTCGTTTTATCTGTTGTTTGTCGGTGAACGCTCTCTACTAGAGTCACACTGGCTCACCTTCGGGTGGGCCTTTCTGCGTTTATA
Transformation of E. coli
Host Strain Consideration
The literature review identifies Escherichia coli Nissle 1917 (EcN) as a safe and clinically studied probiotic strain with immunomodulatory properties and competitive inhibition capabilities, including microcin production and support of epithelial barrier integrity 
Using EcN as the base chassis provides a safety-supported foundation for therapeutic engineering.
Laboratory Workflow
A standard transformation workflow includes:
1.	Assembly of the expression cassette using Gibson or Golden Gate cloning.
2.	Insertion into a plasmid backbone suitable for EcN.
3.	Transformation by electroporation or chemically competent cells.
4.	Verification of expression via PCR, sequencing, and protein assays.
5.	Evaluation of secretion, as the Usp45 signal peptide originates from L. lactis
(its function in E. coli requires empirical confirmation).
Functional Assays Against H. pylori
Co-aggregation Testing
Co-aggregation assays assess whether engineered E. coli can physically bind H. pylori. This is modeled after strains like L. reuteri DSM 17648, which is documented to bind H. pylori clusters and reduce colonization load 
Antimicrobial Activity
The literature describes probiotic mechanisms including secretion of acids and bacteriocin-like substances that directly inhibit H. pylori viability and reduce its growth potential 
Zone-of-inhibition assays or liquid co-culture assays can determine whether the engineered strain reduces H. pylori growth.
Adhesion Inhibition
The engineered strain can be tested for its ability to prevent H. pylori attachment to gastric epithelial cells, mirroring probiotic mechanisms of competitive exclusion described in the literature review 
Immunomodulation
Probiotics can shift cytokine patterns, often increase IL-10 and decreasing inflammatory markers such as IL-8 and TNF-α 
Engineered E. coli can be assessed for similar changes in gastric cell culture models.
Safety Considerations
Safety guidelines in the literature emphasize the need to confirm:
•	absence of virulence factors,
•	absence of mobile antibiotic-resistance genes,
•	genomic stability after modification, and
•	suitability for use in healthy or vulnerable populations.
Applications
The engineered E. coli could serve as:
•	Adjunct therapy, similar to how L. reuteri DSM 17648 or Saccharomyces boulardii can modestly enhance eradication rates when added to standard therapy 
•	A colonization blocker, preventing H. pylori adhesion through co-aggregation or competitive niche occupation.
•	A stabilizer of gut microbiota, helping reduce dysbiosis caused by antibiotic therapy, consistent with probiotic effects documented in the uploaded literature.
Limitations
•	The RBS and signal peptide originate from L. lactis; their performance in E. coli requires experimental validation.
•	The biological function of the INSERT SEQUENCE is unknown in the provided materials and must be experimentally confirmed.
•	Safety and regulatory considerations apply to all genetically modified organisms.
Conclusion
Using the regulatory elements from the uploaded files and the provided insert sequence, an expression system can be constructed and transformed into E. coli, ideally EcN. The literature-supported mechanisms-co-aggregation, competitive exclusion, secretion of antimicrobial factors, and immunomodulation-provide a scientific rationale for developing engineered E. coli strains aimed at reducing H. pylori colonization or improving therapeutic outcomes.
Link (benchling work site): inserted plasmid (https://benchling.com/s/seq-2h4QG4U0b2uIBiavJAQP?m=slm-PzSMMg3qC77gt09cTSeP)
Unmodified Plasmid ( https://benchling.com/s/seq-wZcMxn32mRSie8hVQbnh?m=slm-Di4OIz5aLv4hhCJwfoEQ)
Full Sequence to be inserted (https://benchling.com/s/seq-BvdBmRfrLVnVFLIDSMcb?m=slm-sXYU3HclM4bZpun4dZVr)
