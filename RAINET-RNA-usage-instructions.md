
This document describes how to perform main analysis for the lncRNA scaffolding project and scripts used. 

# Building a RAINET database (InsertionStrategy.py):
## Introduction:
All analysis require a RAINET database which contains information on proteins, RNA, interactions and protein complexes/modules. A scheme of this database (not fully updated) can be found at /documentation/datamodel

## Example command:
`python src/fr/tagc/rainet/core/Rainet.py Insertion -s human -d rainetDB.sqlite -i  resources/insertion_human_rna_real_cutoff50.ini`

# Expression filtering (AnalysisStrategy.py):
## Introduction:
The analysis strategy was coded to produce an overview/basic stats of the contents of the database, filter RNAs (e.g. GENCODE only, certain biotypes) and interactions based on catRAPID cutoff and/or GTEx expression. Due to the large dimension of the interaction files (impossible to insert on RAINET DB), the interaction filter was discontinued (replaced by ReadCatrapid.py). AnalysisStrategy was mainly used for producing set of lncRNAs from GENCODE Basic, to determine which protein-RNA interactions are between co-present (expression data) in X tissues as well as to produce simple statistics on numbers of interactions per molecule. This module has a unittest.
 
## Example command:
`python src/fr/tagc/rainet/core/Rainet.py Analysis -s human -d rainetDB.sqlite -o stats`

# Parse catRAPID files (ReadCatrapid.py)
## Introduction: 
This script was created as a fast and lightweight way to parse and filter large catRAPID interaction files (that would not fit into a RAINET DB). Can filter by interaction, RNA or protein lists. Also produces statistics on number of interactors per protein or RNA. After having a catRAPID interactions file with < 14 million interactions, these can be inserted in a RAINET DB. This module has a unittest.
  
Example command:
`python src/fr/tagc/rainet/core/execution/processing/catrapid/ReadCatrapid.py interactions.txt cutoff50 --interactionCutoff 50`

# Enrichment analysis strategy (EnrichmentAnalysisStategy.py)
## Introduction:
The main analysis of our pipeline. After having a RAINET DB with interactions and protein complex/module tables, enrichment analysis can be run. Enrichment analysis produces a file with results of hypergeometric test between all wanted lncRNAs and a certain protein group dataset (one command is run for each dataset). Also produces statistics on protein group randomisation. This module has a unittest.
 
## Example command:
`python src/fr/tagc/rainet/core/Rainet.py EnrichmentAnalysis -s human -d rainetDB.sqlite -o outputFolder -a CustomCluster -m 0 -i 2 -r 10000 --expressionWarning 1.0 -c 1.58`

Where 'CustomCluster' is dataset of protein groups (in a rainetDB table)

# Enrichment filtering (FilterEnrichmentResults.py)
## Introduction:
After the enrichment analysis, enrichments and lncRNAs can be further filtered based on extra criteria, such as ratio between randomisations and real, co-expression of all components,  specificity/promiscuity and others. Moreover, this script produces results in format to plot enrichment matrices and writes general statistics on enrichments. This module has a unittest.
 
## Example command:
`python src/fr/tagc/rainet/core/execution/analysis/EnrichmentAnalysis/FilterEnrichmentResults.py enrichment_per_rna.tsv enrichment_results.tsv . --minimumRatio 2.0 --matrixValueColumn 8 --filterWarningValue 0`
 
Where ‘enrichment_per_rna.tsv’ and ‘enrichment_results.tsv’ are EnrichmentAnalysis output files.

# Enrichments with experimental interactions (PrioritizeCandidates.py)
## Introduction:
After the enrichment analysis, and enrichment filtering, enrichments can be further prioritized by presence of a known experimental interaction between lncRNA and protein in the complex. The protein is not required to have any interaction prediction data. 
 
## Example command:
`python src/fr/tagc/rainet/core/execution/analysis/EnrichmentAnalysis/PrioritizeCandidates.py rainetDB.sqlite CustomCluster list_enrichments.tsv experimental_interactions.txt`
 
Where 'CustomCluster' is dataset of protein groups (in a rainetDB table)
and where ‘list_enrichments.tsv’ is a list of enrichments that we want to search (can be all), ‘experimental_interactions.txt’ is list of known experimental interactions.
 
# Enrichment-Disease analysis (CommonLncRNAProteinDisease.py)
## Introduction:
After the enrichment analysis and merge of enrichments/candidates from all protein-group datasets, we search for the association of lncRNA and enriched protein groups to the same disease. This module has a unittest.
  
## Example command:
`python src/fr/tagc/rainet/core/execution/analysis/EnrichmentAnalysis/CommonLncRNAProteinDisease.py rainetDB.sqlite lncRNA_disease.txt protein_disease.txt list_enrichments.tsv`
 
This script requires: 1) a RAINET DB, 2) list of disease-associated lncRNAs, 3) list of disease-associated proteins, 4) list of enrichments (can be from several datasets)
