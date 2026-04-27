# Engineering Gut Microflora for the Treatment of H. pylori Infection

## Overview

This project focuses on a targeted, microbiome-friendly approach to treating Helicobacter pylori infections through the engineering of gut microbiota. H. pylori currently affects approximately 50% of the global population and is a primary driver of chronic gastritis, peptic ulcers, and gastric cancer.


Standard antibiotic therapies are increasingly failing due to the rise of multidrug-resistant strains and the formation of protective biofilms by the bacteria. Furthermore, conventional treatments often lead to gut dysbiosis and various systemic side effects. This engineering strategy seeks to improve eradication success, overcome antibiotic resistance, and maintain the natural balance of the gut microbiome


## Biological Rationale

H. pylori utilizes urease activity to neutralize stomach acid, allowing it to survive in highly acidic environments. By engineering a probiotic delivery system (such as E. coli or Lactococcus), we can introduce antagonistic activities directly into the niche occupied by the pathogen. This system is designed to:


Suppress H. pylori colonization through the secretion of targeted antimicrobial peptides.


Regulate and modulate the host immune system response.


Reduce treatment-related side effects by preserving the desirable microflora.


### Genetic Construct Design

The system utilizes a specialized Coding Sequence (CDS) designed for precise expression and secretion. The schematic for the complete system is as follows:


[P1 pH-inducible Promoter] — [Strong RBS] — [Usp45 Signal Peptide] — [MM-1 Guide Peptide] — [Antimicrobial Peptide] — [Strong Terminator]


### Components:

P1 pH-inducible Promoter: Ensures that the antimicrobial protein is only expressed in specific environmental conditions (such as the acidic or fluctuating pH of the stomach).


Strong Ribosome Binding Site (RBS): An AGGAGG sequence used to ensure high translational efficiency.


Usp45 Secretion Signal Peptide: Directs the synthesized fusion protein to be secreted out of the engineered cell.


MM-1 Guide Peptide: Provides targeting or stability for the antimicrobial component.


Antimicrobial Peptide: The active effector molecule designed to inhibit or kill H. pylori.


Strong Terminator: Ensures clean transcriptional termination.


### Molecular Cloning and Assembly

The pUC19 plasmid was selected as the vector for cloning and expression due to its high copy number, flexible Multiple Cloning Site (MCS), and reliable antibiotic selection markers.


### Benchling Workflow:

Sequence Initialization: The DNA sequence was imported into Benchling in linear format to begin annotation.


Annotation and Restriction Analysis: The sequence was screened for restriction sites. HindIII and SacI were identified as the optimal enzymes for the insertion process.


Primer Design: Forward and reverse primers were generated to create the necessary PCR products for assembly.


Backbone Preparation: The pUC19 backbone was prepared by digesting the area between HindIII and SacI.


Assembly: The PCR insert and the linearized backbone were combined to create the final "Untitled Assembly" circular plasmid (approximately 2669 bp).


### Protein Modeling and Bioinformatics

After verifying the genetic assembly, the resulting fusion protein was analyzed to predict its structural viability.


### BLAST Analysis:

A Protein BLAST (NCBI) was performed on the translated sequence. Results showed significant alignments with hypothetical proteins in Escherichia coli and Firmicutes, with identities reaching approximately 71% to 84%.


### Homology Modeling (SWISS-MODEL):

The protein sequence (31 residues) was modeled using the SWISS-MODEL server. The template 4czw.1.A (PAB-dependent poly(A)-specific ribonuclease subunit PAN2) was utilized for structural prediction.


Global Quality: The QMEANDisCo Global Score was 0.30 ± 0.12. Scores under 0.6 generally indicate that the overall system reliability is low, which is expected for such a short peptide sequence.


Statistical Analysis: Ramachandran Plots indicated that 100% of residues were in favored regions. However, specific "Bad Angles" involving residues A22 HIS and A24 HIS were noted, likely representing minor steric hindrances or clashes in the model.


### Visualization (PyMOL):

The final model was exported in PDB format for high-quality visualization. Using PyMOL, the protein structure was optimized for publication-ready imaging.


Coloring: Elements were colored to facilitate residue identification.


Representations: The peptide was visualized using Wire, Surface, and Liquorice representations to understand the potential ligand-binding surface and structural orientation.


# Conclusion
This engineered microflora approach provides a framework for a targeted therapeutic. By utilizing a pH-sensitive promoter and a dedicated secretion signal, the system ensures that the antimicrobial peptides are delivered precisely where H. pylori resides, offering a sophisticated alternative to traditional broad-spectrum antibiotics.


Source References:

NCBI Protein Accession: WP_181411459.1

SWISS-MODEL Project: Assessment 3SXNdw
