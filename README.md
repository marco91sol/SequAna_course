# SequAna_course
List of commands useful for the genome assembly evaluation, genome annotation for the SequAna course.

# Genome assembly and annotation workflow
### From assembly quality assessment to functional annotation

---

# Outline

- Assembly quality assessment
- Repeat annotation
- Gene annotation
- Annotation quality assessment
- Functional annotation

---

# Assembly quality assessment

## Main tools

- **BUSCO** → completeness based on conserved single-copy orthologs
- **Compleasm** → completeness assessment
- **Merqury** → consensus quality and k-mer-based completeness
- **QUAST** → contiguity and assembly statistics
- **gfastats** → contiguity and assembly statistics

---

# BUSCO and Compleasm

## What they measure

- presence of expected conserved genes (universal single-copy genes)
- fraction of:
  - complete single-copy
  - complete duplicated
  - fragmented
  - missing genes

```bash
busco -i assembly.fasta -l lineage -m genome -c cores -o busco_output
```

```bash
compleasm run -t threads -a assembly.fasta -o compleasm_output -l lineage
```

---

# Merqury

## What it measures

Merqury evaluates assembly quality using k-mers from accurate sequencing reads.

## Main outputs

- **QV**: consensus quality value
- **k-mer completeness**
- **spectra plot**

```bash
meryl count k=21 reads.fastq.gz output reads_db
merqury.sh reads_db assembly.fasta merqury_out
```

---

# QUAST

## What it reports

- total assembly size
- number of contigs/scaffolds
- N50 / NG50
- L50
- GC content
- misassemblies if a reference is available

## Interpretation

QUAST is useful to summarize contiguity

```bash
quast.py assembly.fasta -o quast_output -t threads
```
---

# GFAstats

```bash
gfastats assembly.fasta --nstar-report --locale en_US.UTF-8  --tabular
```

---

# Decontamination step with blobtools

## Aim

BlobTools helps detect contamination and taxonomic inconsistency in a genome assembly.

## Main idea

It combines, for each contig or scaffold:

- GC content
- read coverage
- taxonomic assignment

## Why it is useful

It can reveal:

- contaminant contigs
- cobionts or symbionts
- anomalous scaffolds with unusual GC or coverage

```bash
busco --in  ${ASSEMBLY} --mode genome --out busco_out -l metazoa_odb10
blastn -query ${ASSEMBLY} -db nt -outfmt "6 qseqid staxids bitscore std sscinames scomnames" -max_hsps 1 -evalue 1e-25 \
   -out ${OUT} #use even megablast algorithm
minimap2 -t threads -ax map-hifi ${ASSEMBLY} hifi_reads.fastq.gz | samtools sort -o minimap2_hifi.bam
minimap2 -t threads -ax map-ont ${ASSEMBLY} ont_reads.fastq.gz | samtools sort -o minimap2_ont.bam
blobtools add --fasta ${ASSEMBLY} --cov minimap2_hifi.bam --hits ${OUT} \
  --busco busco_out/run_metazoa_odb10/full_table.tsv \
  --taxdump taxdump --create blobdir
blobtools view --local blobdir
```

---

# Repeat annotation

## Why annotate repeats?

Repetitive elements:

- occupy a large fraction of many genomes
- affect assembly quality
- interfere with gene prediction
- carry important evolutionary information

## Main pipelines

- **RepeatModeler2** + **RepeatMasker**
- **EDTA**
- **Earl Grey**

---

# RepeatModeler2 + RepeatMasker

```bash
## 1) Generate RepeatModeler sequence consensus database
BuildDatabase --name assembly_db ${ASSEMBLY}
## 2) RepeatModeler2
RepeatModeler -database assembly_db -threads threads -LTRStruct
## 3) RepeatMasker
RepeatMasker -lib assembly_db-families.fa -xsmall -gff -pa 8 ${ASSEMBLY} #softmasking
```

---

# Earl Grey

```bash
earlGrey -g ${ASSEMBLY} -s ${species} -o ${output} -t 32 -d yes -e yes
```

---

```bash
EDTA.pl --genome ${ASSEMBLY} --step all --overwrite 1 --sensitive 1 --anno 1 --threads 32 --species others --force 1
```

---

## Output

- repeat library
- repeat annotation in GFF/BED format
- genome masking

---

# Gene annotation with EGAPx

## Goal

Predict gene models by integrating multiple evidence types:

- genome assembly
- RNA-seq
- proteins
- ab initio predictions

## Why EGAPx?

EGAPx provides a standardized workflow for eukaryotic genome annotation.

```
python egapx.py $YAML -e slurm -o $OUT
```

---

# Evaluating gene annotation

## Why evaluation is necessary

A gene set may look large and complete, but still contain:

- fragmented genes
- fused models
- false duplications
- poor exon-intron structures
- unsupported proteins

## Main tools

- **AGAT statistics**
- **BUSCO**
- **gffcompare**
- **OMArk**
- **Psauron**

---

# AGAT statistics

## What it provides

General structural statistics for GFF/GTF annotations:

- number of genes
- number of transcripts
- exon/intron counts
- CDS statistics
- gene length distributions

```bash
agat_sp_statistics.pl --gff annotation.gff3 -o agat_stats.txt
```

---

# BUSCO on the resulting annotation file

## Why run BUSCO on predicted proteins?

This evaluates whether the gene annotation recovers expected conserved genes.

- useful for comparing different annotation strategies
- complements structural statistics

```bash
busco -i ${PROTEOME} -l lineage -m prot -o busco_annotation -c cores
```

---

# gffcompare

## What it does

Compares predicted transcripts or annotations against a reference.

## Useful metrics

- sensitivity
- precision
- exon-level agreement
- transcript-level agreement

```bash
gffcompare -r reference_annotation.gtf -o gffcmp predicted_annotation.gtf
```

## The following command generates statistics for each chromosome

```bash
gffcompare --chr-stats -r reference_annotation.gtf -o $PREFIX predicted_annotation.gtf
```

---

# OMArk

## What it measures

OMArk evaluates proteome quality based on evolutionarily informed expectations.

## Why it is useful

It helps to detect:

- missing genes
- fragmented proteins
- duplicated proteins
- inconsistent gene repertoires
- putative contaminants

```bash
omamer search --db LUCA.h5 --query ${PROTEOME} --out ${PROTEOME%faa}omamer
omark -f ${PROTEOME%faa}omamer -d LUCA.h5 -o ${PROTEOME%faa}omark_folder
```

---

# Psauron

## What it does

Psauron helps identify suspicious gene models based on protein sequence properties.

## Why it matters

It can flag annotations that are unlikely to represent real proteins.

```bash
psauron -i ${PROTEOME} -o ${PROTEOME%faa}psauron.csv -p
```

---

# Functional annotation with InterProScan

## Goal

Assign biological meaning to predicted proteins.

## InterProScan integrates

- protein domains
- signatures from multiple databases
- GO terms
- pathway-related annotations

## Typical outputs

- domain architecture
- functional families
- GO annotations

```bash
interproscan.sh -i ${PROTEOME} -iprlookup -goterms -o proteins.interproscan.tsv -pa -f tsv -f xml -f gff3 -cpu cores
```

---

# From raw assembly to biological interpretation

## Complete workflow

1. assess assembly quality
2. annotate repeats
3. predict genes
4. evaluate annotation quality
5. assign protein function

---

# Take-home messages

- No single metric is sufficient to evaluate an assembly and the related annotation.
- Repeat masking strongly affects downstream gene prediction.
- Gene annotation requires both prediction and validation.
- Functional annotation is essential to move from sequence to biology.

---
