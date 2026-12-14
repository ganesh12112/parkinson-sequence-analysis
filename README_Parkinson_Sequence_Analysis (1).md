# Comparative Sequence Analysis of Parkinson’s Disease-Associated Genes

**Research area:** Bioinformatics | Computational Genomics | Sequence Analysis  
**Organism:** *Homo sapiens*  
**Reference genome:** GRCh38.p14  
**Tools:** Python, Biopython, Pandas, NumPy, Matplotlib

## 1\. Project Overview

Parkinson’s disease is a progressive neurological disorder associated with several genetic factors. This project focuses on the comparative sequence analysis of five genes associated with Parkinson’s disease:

* **SNCA** – Alpha-synuclein
* **LRRK2** – Leucine-rich repeat kinase 2
* **PRKN** – Parkin
* **PINK1** – PTEN-induced kinase 1
* **PARK7** – DJ-1

The project uses reference genomic, transcript, coding DNA sequence (CDS), and protein records obtained from NCBI.

A Python-based bioinformatics workflow was developed to examine sequence characteristics, annotation records, transcript diversity, coding-sequence quality, translation consistency, and protein composition.

The objective is to understand how the sequence characteristics and available reference annotations differ across these five genes.

## 2\. Research Question

What are the differences in genomic, transcript, coding-sequence, and protein-level characteristics among five selected Parkinson’s disease-associated genes?

### Specific Questions

1. How do the genomic sequence lengths differ among the selected genes?
2. How does transcript length and transcript record diversity vary?
3. Do the coding sequences pass basic sequence-quality checks?
4. Do translated CDS records match their corresponding annotated protein sequences?
5. How do protein lengths and amino-acid compositions differ?
6. What limitations arise when analyzing reference annotation records?

## 3\. Objectives

* Retrieve reference sequence data for five selected human genes from NCBI.
* Organize genomic, transcript, CDS, and protein FASTA records.
* Examine transcript lengths and RefSeq record classifications.
* Perform basic CDS quality-control checks.
* Validate CDS translations against annotated protein sequences.
* Calculate protein lengths and amino-acid composition.
* Compare sequence characteristics across the selected genes.
* Generate visualizations and export analysis results as CSV files.

## 4\. Data Sources

The sequence records were obtained from the NCBI Datasets gene package.

**Reference assembly:** GRCh38.p14

The analysis uses the following data files:

|File|Description|
|-|-|
|`gene.fna`|Genomic nucleotide sequences|
|`rna.fna`|RNA transcript sequences|
|`cds.fna`|Coding DNA sequences|
|`protein.faa`|Protein sequences|
|`data\\\_report.jsonl`|Gene annotation metadata|
|`dataset\\\_catalog.json`|Dataset package information|

The analysis distinguishes between curated and predicted RefSeq records.

* `NM\\\_` – Curated protein-coding mRNA
* `NR\\\_` – Curated non-coding RNA
* `XM\\\_` – Predicted protein-coding mRNA
* `XR\\\_` – Predicted non-coding RNA
* `NP\\\_` – Curated protein
* `XP\\\_` – Predicted protein

Record counts depend on the NCBI annotation package and its release.

## 5\. Repository Structure

```text
parkinson-sequence-analysis/
│
├── README.md
│
├── notebooks/
│   └── Parkinson\\\_Sequence\\\_Analysis\\\_Complete1.ipynb
│
├── raw/
│   └── data/
│       ├── gene.fna
│       ├── rna.fna
│       ├── cds.fna
│       ├── protein.faa
│       ├── data\\\_report.jsonl
│       └── dataset\\\_catalog.json
│
├── final\\\_results/
│   ├── amino\\\_acid\\\_composition.csv
│   ├── cds\\\_inventory.csv
│   ├── cds\\\_protein\\\_translation\\\_validation.csv
│   ├── cds\\\_quality\\\_control.csv
│   ├── gene\\\_level\\\_summary.csv
│   ├── genomic\\\_record\\\_inventory.csv
│   ├── nucleotide\\\_sequence\\\_metrics.csv
│   ├── protein\\\_inventory.csv
│   ├── protein\\\_quality\\\_control.csv
│   ├── protein\\\_summary.csv
│   ├── record\\\_counts.csv
│   ├── representative\\\_transcript\\\_audit.csv
│   ├── representative\\\_transcript\\\_protein\\\_mapping.csv
│   ├── transcript\\\_class\\\_counts.csv
│   ├── transcript\\\_inventory.csv
│   └── transcript\\\_summary.csv
│
├── results/
│   └── Generated plots and analysis outputs
│
├── Parkinson\\\_Sequence\\\_Analysis\\\_Report.pdf
└── md5sum.txt,requirements.txt
```

## 6\. Methodology

### 6.1 Sequence Data Collection and Inspection

The downloaded FASTA records were processed using Biopython's `SeqIO` module.

Sequence identifiers, descriptions, record counts, and sequence lengths were inspected to organize the data for downstream analysis.

### 6.2 Genomic Sequence Analysis

The selected genomic records were examined to determine:

* Genomic sequence length
* GC percentage
* Nucleotide composition
* Reference accession information

The analysis uses the selected GRCh38 reference records for comparison.

### 6.3 Transcript Analysis

Transcript records were grouped by gene and examined for:

* Total transcript records
* Minimum and maximum transcript lengths
* Transcript length ranges
* RefSeq record classifications

Curated and predicted transcript records were considered separately.

### 6.4 CDS Quality Control

Coding DNA sequences were evaluated using basic quality checks:

* Sequence length
* Length divisibility by three
* Ambiguous nucleotide count
* GC percentage

These checks help identify basic sequence inconsistencies before translation analysis.

### 6.5 CDS-to-Protein Translation Validation

CDS sequences were translated using Biopython.

The resulting amino-acid sequences were compared with the annotated protein FASTA records.

The validation examined:

* Presence of terminal stop codons
* Presence of internal stop codons
* Exact translated sequence matches
* Corresponding protein accession records

Multiple protein accessions were retained when they represented identical amino-acid sequences.

### 6.6 Protein Sequence Analysis

Protein records were analyzed for:

* Protein sequence length
* Minimum and maximum protein lengths
* Average protein length
* Amino-acid composition
* Percentage distribution of the 20 standard amino acids

### 6.7 Representative Transcript Audit

The project includes a representative transcript audit to document whether a selected transcript has MANE Select or RefSeq Select support.

A representative transcript should not be assigned based only on sequence length, FASTA order, or accession prefix. Its selection status requires verification against the relevant NCBI annotation records.

### 6.8 Data Visualization and Export

Pandas and Matplotlib were used to organize, summarize, and visualize the results.

Derived tables were exported as CSV files for further inspection and reporting.

## 7\. Key Results

The analysis produced the following observations from the downloaded reference records.

|Analysis|Main observation|
|-|-|
|Genomic sequence length|PRKN had the longest selected genomic record (1,380,350 bp).|
|Transcript diversity|61 transcript records were identified across the five genes.|
|Transcript length range|LRRK2 showed the largest transcript length range (7,072 nt).|
|CDS quality control|All 56 CDS records passed the length-divisible-by-three check.|
|Ambiguous nucleotides|No ambiguous bases were detected in the 56 CDS records.|
|Translation validation|All 56 CDS records had exact translated protein sequence matches.|
|Protein records|56 protein records were analyzed.|
|Representative transcript audit|MANE Select or RefSeq Select status remains to be verified for the five genes.|

These findings describe the downloaded reference annotation records. They do not establish disease mechanisms or the functional consequences of sequence differences.

## 8\. Scope and Limitations

### Project Scope

This project focuses on reference-based comparative sequence analysis.

It includes:

* Genomic sequence analysis
* Transcript inventory and classification
* CDS quality control
* CDS-to-protein translation validation
* Protein length analysis
* Amino-acid composition analysis
* Annotation and isoform record auditing

### Limitations

1. The study uses reference sequences rather than patient-derived genetic data.
2. The results depend on the NCBI annotation package and its release.
3. Predicted and curated RefSeq records represent different annotation categories.
4. Genomic DNA, RNA transcript, and CDS lengths represent different biological sequence types and should not be interpreted interchangeably.
5. Multiple accessions can represent identical protein sequences.
6. Amino-acid composition differences alone cannot establish protein function, pathogenicity, or disease causation.
7. Representative transcript selection requires independent MANE Select or RefSeq Select verification.

### Outside the Scope

The current project does not include:

* Patient mutation analysis
* Gene-expression analysis
* Disease-risk prediction
* Protein structure prediction
* Molecular docking
* Machine-learning-based prediction
* Functional validation of disease-associated variants

## 9\. Tools and Technologies

|Tool|Application|
|-|-|
|Python|Main programming language|
|Biopython|FASTA processing and sequence translation|
|Pandas|Data organization and analysis|
|NumPy|Numerical operations|
|Matplotlib|Data visualization|
|Jupyter Notebook|Reproducible analysis workflow|
|NCBI Datasets|Reference sequence and annotation data|

## 10\. Reproducibility

The notebook and input data are organized to support reproducibility.

To reproduce the analysis:

1. Clone or download the repository.
2. Install the required Python packages.
3. Ensure the NCBI input files are available in `raw/data/`.
4. Open the notebook inside the `notebooks/` directory.
5. Configure the project directory if required.
6. Execute the notebook cells in sequence.
7. Review the exported CSV files and visualizations.

Install the required packages:

```bash
pip install biopython pandas numpy matplotlib jupyter
```

The original downloaded reference files should be preserved without modification. Derived analysis outputs should remain separate from the raw data.

## 11\. Conclusion

This project presents a reproducible Python-based workflow for comparative sequence analysis of five Parkinson’s disease-associated genes.

By examining genomic records, transcript diversity, CDS quality, translation consistency, and protein composition, the study provides a structured overview of their reference sequence characteristics.

The project also demonstrates the use of Python and Biopython for organizing and validating biological sequence data.

The findings provide a foundation for further computational investigation while maintaining a clear distinction between descriptive sequence analysis and biological or clinical interpretation.

## 12\. Acknowledgements

The reference sequence and annotation data used in this project were obtained from the National Center for Biotechnology Information (NCBI).

The analysis was performed using open-source Python libraries, including Biopython, Pandas, NumPy, and Matplotlib.

