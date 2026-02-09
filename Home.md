# PALMER Ver2.3

- PALMER detects non-reference MEIs (LINE, Alu, SVA, and HERVK) and other insertions (e.g., NUMTs, HPV insertions) from the genomic DNA.
- PALMER detects non-reference germline and somatic insertion signals of your interest.
- PALMER works on whole-genome long-reads (PacBio&ONT), assembled contigs, targeted long-reads (see NanoPal, https://github.com/WeichenZhou/NanoPal-and-Cas9-targeted-enrichment-pipelines), and single-cell long-reads (see PALMESOM, https://github.com/HelloYanming/PALMESOM).
- PALMER utilizes multi-threads for runs and outputs calls with consensus sequence and genotype (use caution) in VCF.
- For MEIs, it characterizes hallmark features within MEIs, including TSD motifs, 5' inverted sequence, 5' or 3' transduction sequence, polyA-tail, and reports sequences for each high-confidence candidate insertion. The ideal structure of an MEI event would be 5’-TSD-(5'TransD)-(5'inverted)-MEI-polyA-(3'TransD-polyA)-TSD-3’.

## The most recent version is 2.3.3. See [Changelog](Changelog)

## Wiki Organization

- [Installation](Installation)
- [Quickstart](Quickstart)
- [Parameters](Parameters)
- [Examples](Examples)
- [Output Files](Output-Files)
- [Recommendations](Recommendations)
- [Citation](Citation)
- [Changelog](Changelog)

## Repository

- Main code repo: [WeichenZhou/PALMER](https://github.com/WeichenZhou/PALMER)

## Contact

- arthurz@umich.edu

## Copyright

Copyright (c) 2018-2026 Weichen Arthur Zhou @ UMich&Fudan&HUST
