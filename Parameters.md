## Required

```text
--input
         aligned long-read sequencing BAM file with directory path

--workdir
         the user's working directory. Please follow the format /your/working/directory/ !!don't forget the last '/'!!

--ref_ver (options: hg19, GRCh37, GRCh38 or other)
         reference genome used for the aligned file ('other' option for the customized genome out of hg19, GRCh37, or GRCh38)

--ref_fa
         indexed fasta file of the reference genome, fasta file with the directory path used for the aligned bam/cram file (wrong reference will cause error information)

--type (options: LINE, ALU, SVA, HERVK, or CUSTOMIZED (if you want to set up your customized sequence))
         type of MEIs or other kinds of insertions to detect

--mode (options: raw, or asm)
         type of input sequencing to be processed (raw: raw nanopore/PacBio-sub reads; asm: assembled contigs)

--chr (default: ALL (for whole genome, not recommended); options: chromosome1, chromosome2, ...chromosomeY)
         chromosome name for PALMER to run. !!The chromosome names should be consistent with the ones in the reference genome version!! e.g. for GRCh37, to run PALMER on chromosome1, the option should be '1', while for GRCh38 it should be 'chr1'
```

## Optional

```text
--start (default: Null)
         start position in the genome for PALMER to run (default is null). !!It should go with --end if assigned

--end (default: Null)
         end position in the genome for PALMER to run (default is null). !!It should go with --start if assigned

--custom_seq (default: Null)
         .fasta file with the directory path to customize your insertion finding. e.g., NUMTs, MEIs in other species.

--TSD_finding (Fixed: TRUE for all MEIs, or default: FALSE for CUSTOMIZED insertion)
         whether to run the TSD motif finding module for your insertion calling

--mapq (default: MAPQ=10)
        the minimum MAPQ of the read for PALMER to process

--thread (default: number of available hardware threads)
        number of concurrent region workers to launch during preprocessing and calling

--GT (default: 0, still under development & use caution)
        optional genotyping toggle; keep 0 to skip genotyping or set to 1 to run the genotype likelihood module before VCF generation

--len_custom_seq (optional; required only for CUSTOMIZED + TSD_finding + --3end_require 1)
         integer value for the length of your customized sequence WITHOUT polyA tract

--3end_require (optional, default: 0)
         set to 1 to enforce the customized sequence 3' end requirement in CUSTOMIZED + TSD_finding mode; keep 0 to disable the customized qstart cap

--L_len (default: 25bp)
         the minimum length of putative LINE-1 aligned to L1.3 sequences

--output (default: output)
         the prefix of the output file

--intermediate (optional, default: 0)
         omit to delete intermediate subfolders after completion; set to 1 to retain them
```
