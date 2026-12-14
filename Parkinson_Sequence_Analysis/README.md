# Comparative Sequence Analysis of Selected Parkinson's Disease-Associated Genes

**Organism:** *Homo sapiens*  
**Project level:** Beginner bioinformatics  
**Research area:** Computational genomics and sequence bioinformatics  
**Tools:** Python, Biopython, Pandas, NumPy, Matplotlib

## 1\. Project overview

This project builds a reproducible sequence-analysis workflow for five
Parkinson's disease-associated genes:

* **SNCA** --- alpha-synuclein
* **LRRK2** --- leucine-rich repeat kinase 2
* **PRKN** --- parkin
* **PINK1** --- PTEN-induced kinase 1
* **PARK7** --- DJ-1

The project examines reference sequences at four biological levels:

1. Genomic DNA
2. RNA transcripts
3. Coding DNA sequences (CDS)
4. Protein sequences

The aim is to describe and compare sequence characteristics, including
sequence length, nucleotide composition, GC percentage, protein length,
amino-acid composition and annotated isoform records.

## 2\. Research question

**What are the sequence characteristics of five selected Parkinson's
disease-associated genes at the DNA, transcript, coding-sequence and
protein levels, and how do their characteristics differ?**

### Supporting questions

1. How do the lengths of the selected gene sequences and transcripts
differ?
2. What is the GC percentage of their coding sequences?
3. How does amino-acid composition vary between their encoded proteins?
4. Do selected genes have multiple annotated transcript or protein
isoforms?
5. What biological information can be obtained from these sequence
characteristics?

## 3\. Objectives

* Retrieve human reference sequences from NCBI.
* Validate and organize FASTA records.
* Analyze genomic DNA length and nucleotide composition.
* Analyze transcript lengths and record classes.
* Calculate CDS length and GC percentage.
* Translate CDS records and compare translations with protein FASTA
sequences.
* Analyze protein length and amino-acid composition.
* Audit transcript and protein isoform records.
* Visualize the results and interpret them within the study's
limitations.

## 4\. Data sources and inputs

The project uses an NCBI Datasets gene package for the five selected
human genes.

Place the downloaded files in `raw/data/`:

File                     Description

\---

`gene.fna`               Genomic nucleotide FASTA records
`rna.fna`                RNA transcript FASTA records
`cds.fna`                Coding DNA sequence FASTA records
`protein.faa`            Protein FASTA records
`data\\\_report.jsonl`      Gene-level annotation metadata
`dataset\\\_catalog.json`   Dataset package catalog, if supplied

The genomic analysis is intended to use the **GRCh38.p14** assembly. The
notebook checks expected genomic RefSeq accessions for each gene before
selecting records.

Record classes are kept distinct where possible:

* `NM\\\_`: curated RefSeq protein-coding mRNA
* `NR\\\_`: curated RefSeq non-coding RNA
* `XM\\\_`: predicted RefSeq protein-coding mRNA
* `XR\\\_`: predicted RefSeq non-coding RNA
* `NP\\\_`: curated RefSeq protein
* `XP\\\_`: predicted RefSeq protein

Record counts describe the downloaded package and its annotation
release. They should not be treated as a complete catalogue of all known
biological isoforms.

## 5\. Repository structure

Expected project structure:

``` text
Parkinson\\\_Sequence\\\_Analysis/
├── Parkinson\\\_Sequence\\\_Analysis\\\_Complete.ipynb
├── README.md
├── raw/
│   └── data/
│       ├── gene.fna
│       ├── rna.fna
│       ├── cds.fna
│       ├── protein.faa
│       ├── data\\\_report.jsonl
│       └── dataset\\\_catalog.json
└── final\\\_results/
    ├── record\\\_counts.csv
    ├── genomic\\\_record\\\_inventory.csv
    ├── transcript\\\_inventory.csv
    ├── transcript\\\_summary.csv
    ├── transcript\\\_class\\\_counts.csv
    ├── cds\\\_inventory.csv
    ├── cds\\\_quality\\\_control.csv
    ├── cds\\\_protein\\\_translation\\\_validation.csv
    ├── protein\\\_inventory.csv
    ├── protein\\\_quality\\\_control.csv
    ├── protein\\\_summary.csv
    ├── amino\\\_acid\\\_composition.csv
    ├── nucleotide\\\_sequence\\\_metrics.csv
    ├── representative\\\_transcript\\\_audit.csv
    ├── representative\\\_transcript\\\_protein\\\_mapping.csv
    ├── gene\\\_level\\\_summary.csv
    └── \\\*.png
```

The notebook uses a `final\\\_results/` folder in the troubleshooting
configuration. If the output folder is changed, update the notebook path
accordingly.

## 6\. Methodology

### 6.1 Load and inspect records

Biopython `SeqIO` is used to read FASTA files. Record counts,
identifiers and descriptions are inspected before analysis.

### 6.2 Metadata and transcript inventory

Gene symbols, GeneIDs, accessions and RefSeq record classes are
extracted from FASTA descriptions. Transcript counts and length
summaries are calculated by gene.

### 6.3 CDS quality checks

For each CDS record, the notebook calculates length, A/C/G/T counts,
ambiguous-base count and GC percentage. Length divisibility by three is
used as a basic coding-frame check.

### 6.4 CDS-to-protein validation

CDS sequences are translated using Biopython. A terminal stop symbol is
removed before exact comparison with protein FASTA sequences. All exact
protein accession matches are retained because different accessions can
have identical amino-acid sequences. Records without an exact match are
flagged for review rather than force-matched.

### 6.5 Protein composition

Protein lengths and the percentage composition of the 20 standard amino
acids are calculated. Non-standard symbols are counted separately.

### 6.6 Genomic DNA analysis

The notebook selects the expected GRCh38.p14 genomic RefSeq record for
each gene and calculates genomic-region length and GC percentage.

### 6.7 Representative transcript and isoform audit

The intended selection hierarchy is:

1. MANE Select, if available.
2. RefSeq Select, if available.
3. Otherwise, a suitable reviewed RefSeq transcript with a documented
justification.

The notebook intentionally does not infer MANE/RefSeq Select status from
FASTA order, sequence length or accession prefix. Representative
accessions must be verified against NCBI annotation records and entered
in the notebook.

### 6.8 Visualization and export

The notebook produces comparative plots and exports derived tables as
CSV files. Original NCBI input files are not modified.

## 7\. Running the notebook

### Requirements

Install the required Python packages in your environment:

``` bash
pip install biopython pandas numpy matplotlib jupyter
```

### Steps

1. Download or clone the project repository.
2. Place the NCBI input files in `raw/data/`.
3. Open `Parkinson\\\_Sequence\\\_Analysis\\\_Complete.ipynb` in Jupyter
Notebook or JupyterLab.
4. Set `PROJECT\\\_DIR` to the actual project folder on your computer.
5. Confirm that the notebook detects the input files.
6. Run notebook cells in order.
7. Review any flagged CDS/protein mapping mismatches.
8. Verify representative transcript accessions on NCBI before treating
them as final.
9. Review the CSV tables and plots saved in the results directory.

Example Windows project path:

``` python
PROJECT\\\_DIR = Path(
    r"C:\\\\Users\\\\your\\\_user\\\\Downloads\\\\Parkinson\\\_Sequence\\\_Analysis"
)
RAW\\\_DIR = PROJECT\\\_DIR / "raw" / "data"
RESULTS\\\_DIR = PROJECT\\\_DIR / "final\\\_results"
RESULTS\\\_DIR.mkdir(parents=True, exist\\\_ok=True)
```

Use your actual Windows username and folder location in place of the
example.

## 8\. Expected outputs

The notebook generates tables for:

* FASTA record counts
* Genomic record inventory
* Transcript inventory, lengths and RefSeq classes
* CDS inventory and quality checks
* CDS translation-to-protein validation
* Protein inventory, lengths and quality checks
* Amino-acid composition
* Nucleotide sequence metrics
* Representative transcript audit
* Representative transcript-to-protein mapping
* Combined gene-level summary

It also generates plots for transcript/CDS length comparisons, GC
percentage and amino-acid composition.

These are analysis outputs. Their numerical values must be obtained by
running the notebook on the downloaded input files; this README does not
claim uncomputed findings.

## 9\. Scope and limitations

### Included

* Five selected human genes.
* Reference genomic DNA, transcript, CDS and protein sequences.
* Sequence length and composition analysis.
* Basic annotation and isoform auditing.
* Reproducible analysis with Python and Biopython.

### Excluded

* Patient mutation analysis.
* Disease-risk prediction.
* Gene-expression analysis.
* Protein structure prediction.
* Molecular docking.
* Machine learning.
* Claims that sequence-composition differences cause Parkinson's
disease.

### Interpretation limitations

* Genomic DNA, transcript and CDS lengths describe different
biological sequence categories.
* Curated and predicted RefSeq records must not be treated as
equivalent evidence.
* A CDS length divisible by three is a basic quality check, not
complete validation of an annotation.
* An exact translated sequence match supports sequence-level
correspondence, but accession relationships and annotation status
should also be checked.
* Different genes encode proteins with different functions. Pairwise
alignment across all five proteins is not automatically biologically
meaningful. Alignment should be limited to justified homologous
sequences or relevant isoform comparisons.
* Sequence composition alone does not establish pathogenicity, protein
function or disease causation.

## 10\. Reproducibility and data handling

* Preserve the downloaded NCBI files in `raw/data/` without editing
them.
* Keep derived tables and figures separate from raw inputs.
* Record the NCBI download date, assembly accession and annotation
release used.
* Record the Python and package versions used for the final analysis.
* Document the evidence used to choose each representative transcript.
* Investigate flagged records and document decisions; do not silently
discard mismatches.

## 11\. Project status

This repository contains the notebook workflow and analysis framework.
The project should be considered complete only after:

* all notebook cells run successfully on the intended dataset;
* genomic records are confirmed to be from GRCh38.p14;
* CDS/protein mismatches have been reviewed;
* representative transcript choices have been verified and documented;
* exported tables and figures have been inspected; and
* the results and discussion have been written from the actual
outputs.

## 12\. Acknowledgements

Reference sequence and annotation data are obtained from **NCBI**. This
project uses Biopython for sequence handling and translation, and the
Python scientific ecosystem for tabular analysis and visualization.



