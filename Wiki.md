# Overview

PryfynMeth is a set of scripts that are designed to streamline the steps between methylation read alignment and differential methylation analysis in invertebrate systems. Invertebrate methylation data is handled differently than mammalian methylation data because of the lower levels of methylation observed. The main features of the PryfynMeth pipeline are to prepare the files for a binomial test, performing the binomial test, filtering the results based on coverage and methylation status, and getting the files into the correct format for differential methylation analysis. 

PryfynMeth can handle output files from Nanopore's modkit tool, and the whole genome bisulphite aligner Bismark (both stranded and destranded). 

# Installation

Download the Repository:

```bash
git clone https://github.com/C-L-Thomas/PryfynMeth.git
```

Install:

```bash
pip install .
```

Test the Installation:

```bash
python PryfynMeth/pryfynmeth/binomial.py \
  -meta PryfynMeth/test_data/binomial/metadata.txt \
  -platform illu \
  -i PryfynMeth/test_data/binomial/input_dir \
  -o test
```


# Preprocessing

When studying DNA methylation, one may want to reduce the number of input sites for differential methylation analysis to improve the statistical power of the differential analysis. Reducing the number of tests (input sites / rows) lessens the penalty incurred by corrections for multiple comparisons, thereby increasing the chance of detecting truly differentially methylated sites. In insect species, where large portions of the genome are never methylated, a good way of doing this is by using a binomial test to determine whether the site methylated to remove sites that are never methylated from the differential analysis. For example, in some Nasonia vitripennis studies, this can reduce the input sites from 33 million to 300,000.

Binomial tests are commonly used in insect methylation studies. However, slight variations to their pipelines can result in differences in the differential result. I wanted to develop a tool that would allow people to easily run many variations of the pipeline flow, so they could determine how each of these variants impact their results. The preprocessing steps are designed to get Nanopore and whole genome bisulphite sequencing files to the point where they are ready for a binomial test. In addition, there are some additional quirks to the different types of input files that need to be ironed out to (explained in the sections below). 

## Whole Genome Bisulphite Sequencing Preprocessing
Whole genome bisulphite sequencing files are frequently generated with Illumina sequencing. The PryfynMeth pipeline can handle file types output from the **Bismark Bisulfite Read Mapper and Methylation Caller** pipeline. An example Snakemake of the pipeline can be seen [here](https://github.com/C-L-Thomas/PryfynMeth/blob/main/Bisulphite_Data/snakefile).

Using the Bismark `coverage2cytosine` command outlined in the Snakemake above, you can generate either **stranded** or **destranded** data:

- **Stranded data** has the `+` and `-` strands as separate entities.
- **Destranded data** merges strands. For CpGs, destranding might be preferable, especially with low coverage.

### Example: Stranded vs Destranded

| **Chr** | **Start** | **Strand** | **Methylation Fraction** | **Type**     |
|--------|------------|-------------|---------------------------|----------------|
| Chr1   | 101        | +           | 8/9                       | Stranded       |
| Chr1   | 102        | -           | 11/15                     | Stranded       |
| Chr1   | 101        | *           | 19/24                     | Destranded     |

>  If filtering on coverage (e.g., coverage < 10), you may discard useful strand data (e.g., 8/9 becomes 0/0). Destranding helps preserve meaningful information in such cases.

### Input File Types

- **Stranded**: Output from `bismark_methylation_extractor` with the `--report` flag (ends in `*report.txt`). Used directly in `binomial.py`.
- **Destranded**: Output from `coverage2cytosine` with `--merge_CpGs`, typically `*.cov` files. 

### Run the Preprocessing Script

```bash
python pryfynmeth/bisulphite_preprocessing.py -i Input -o all_Input -type stranded / destranded --output_type all, coverage or shared #OPTION_DEPENDENT:template_cov_file.cov
```

#### Options:

- `-i` — Input folder: cov or report files.
- `-o` — Output folder: reformatted files to be used by `binomial.py`.
- `-type` — `stranded` or `destranded`.
- `-output_type` — One of: `all`, `coverage`, or `shared`.

>  For **destranded**, a "template" cov file is needed (see below).

---

### `bisulphite_preprocessing.py` with Stranded Data

The following will retain every row for stranded methylation data. This approach will ensure each sample is treated the same in FDR:

```bash
python pryfynmeth/bisulphite_preprocessing.py -i Input -o all_Input -type stranded --output_type all
```
The following will retain every row that has coverage in at least 1 sample for stranded methylation data. This approach will ensure each sample is treated the same in FDR, but will minimise the number of rows (potentially not by much):

```bash
python pryfynmeth/bisulphite_preprocessing.py -i Input -o all_Input -type stranded --output_type shared
```

---

###  `bisulphite_preprocessing.py` with Destranded Data

The following will retain every row for stranded methylation data. This approach will ensure each sample is treated the same in FDR. Note that a template cov file is needed to be added:

```bash
python pryfynmeth/bisulphite_preprocessing.py -i Input -o all_Input -type destranded --output_type all template_cov_file.cov
```

To generate the template cov file, you will need to rerun coverage2cytosine, artificially creating coverage at each genomic CpG. Take any of your CpG report.txt files and run this:

```bash
awk '$6 == "CG" { print $1, $2, $3, 10, 10, $6, $7 }' OFS="\t" file.CpG_report.txt > fake_CpG_report.txt

/Bismark-0.24.2/coverage2cytosine \
  -o master_cpg.cov --merge_CpGs \
  --genome_folder /path_to_genome/  fake_CpG_report.txt 

cut -f1-3 master_cpg.cov.CpG_report.merged_CpG_evidence.cov > template_cov_file.cov
```

The following will retain every row that has coverage in at least 1 sample for stranded methylation data. This approach will ensure each sample is treated the same in FDR, but will minimise the number of rows (potentially not by much):

```bash
python pryfynmeth/bisulphite_preprocessing.py -i Input -o all_Input -type destranded --output_type shared
```

The following will only keep rows with coverage in each individual sample. This approach will result in each sample being treated differently with FDR, but will reduce the number of tests:

```bash
python pryfynmeth/bisulphite_preprocessing.py -i Input -o all_Input -type destranded --output_type coverage
```


## Nanopore Preprocessing