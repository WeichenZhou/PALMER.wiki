* Running PALMER on your aligned sequences on the GRCh37 reference genome to call LINE-1 insertions in chromosome 3 at positions from 200,000 to 400,000.

```bash
./PALMER --input $DirPath/your.bam.file --workdir $DirPath/ --ref_ver GRCh37 --output your.output.prefix --type LINE --mode raw --chr 3 --start 200000 --end 400000 --ref_fa $your.reference.file.path/hs37d5.fa --thread (int)
```

* Running PALMER on your aligned assembled contigs in CRAM based on the GRCh38 reference genome to call SVA insertions in chromosome 3.

```bash
./PALMER --input $DirPath/your.cram.file --workdir $DirPath/ --ref_ver GRCh38 --output your.output.prefix --type SVA --mode asm --chr chr3 --ref_fa $your.reference.file.path/GRCh38.fa --thread (int)
```

* Running PALMER on your aligned BAM to call Alu insertions in chromosome 2a of the chimpanzee genome.

```bash
./PALMER --input $DirPath/your.bam.file --workdir $DirPath/ --ref_ver other --output your.output.prefix --type ALU --mode raw --chr chr2a(chr.name.based.on.your.reference.fa) --ref_fa $your.reference.file.path/your.reference.fa --thread (int)
```

* Running PALMER on your aligned BAM to call NumtS in chromosome 5 of the chimpanzee genome.

```bash
./PALMER --input $DirPath/your.bam.file --workdir $DirPath/ --ref_ver other --output your.output.prefix --chr chr5 --mode raw --ref_fa $your.reference.file.path/your.reference.fa --type CUSTOMIZED --custom_seq $your.custom_seq.file.path/Clint.mt --thread (int)
```

* Running PALMER on your aligned BAM to call LINE-1 insertions in chromosomeX of the mouse genome.

```bash
./PALMER --input $DirPath/your.bam.file --workdir $DirPath/ --output your.output.prefix --chr chrX --ref_ver other --mode raw --ref_fa $your.reference.file.path/your.reference.fa --type CUSTOMIZED --custom_seq $your.custom_seq.file.path/L1MdA_consensus.fa --TSD_finding TRUE --len_custom_seq (int) --thread (int)
```

* A callset of non-reference L1Hs in HG002, HG003, and HG004 [a Personal Genome Project trio derived from the Genome in a Bottle (GIAB) Consortium] using PALMER is available under:

```text
ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/AshkenazimTrio/analysis/PacBio_PALMER_11242017/
```
