# Overview

PryfynMeth is a set of scripts that are designed to streamline the steps between methylation read alignment and differential methylation analysis in invertebrate systems. Invertebrate methylation data is handled differently than mammalian methylation data because they posses low-methylation levels. As a consequence, false positive methylation calls can quickly accumulate. In addition, low coverage, noisy signal and weak methylation patterns contribute to falsely calling methylation. A binomial test can help filter out CpGs that appear methylated by chance due to model overconfidence or noise. The main features of the PryfynMeth pipeline are to prepare the files for a binomial test, performing the binomial test, filtering the results based on coverage and methylation status, and getting the files into the correct format for differential methylation analysis. 

![](https://github.com/C-L-Thomas/PryfynMeth/blob/main/supplementary/workflow.png)

PryfynMeth can handle output files from Nanopore's modkit tool, and the whole genome bisulphite aligner Bismark (both stranded and destranded). 

# Installation

Download the Repository:

```bash
git clone https://github.com/C-L-Thomas/PryfynMeth.git
```

Install:

```bash
cd PryfynMeth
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

Example: Stranded vs Destranded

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

Arguements:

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

The PryfynMeth pipeline can handle **Nanopore files** that have been processed through the **modkit basecaller**. An example workflow script is available [here](https://github.com/C-L-Thomas/PryfynMeth/blob/main/Nanopore_WorkFlow/Example_Workflow.sh). These output files will contain a mixture of **hydroxymethylation and methylation** calls, and will include only sites with coverage. Like whole-genome bisulphite sequencing, you can choose how to handle genomic CpGs:

- **All genomic CpGs** – ensures uniform multiple testing across samples.
- **CpGs with coverage in ≥1 sample** – reduces total tests, still equalizes FDR across samples.
- **CpGs with coverage per sample** – allows maximum reduction in tests, but treats samples differently in FDR correction.

```bash
python pryfynmeth/nanopore_preprocessing.py -i Input/ -ref cpgs.bed -reduce
```

Arguments:

- `-i` — Input folder: BED output from modkit.
- `-ref` — Reference BED file (from modkit’s `motif` command, see below).
- `-reduce` — Keeps the same number of rows across all samples, but removes sites that never have coverage.

---

If you wish to run samples and only retain their individual coverages, the modkit output beds already do this. So to split hydroxymethylation and methylation you only need to run:


```bash
python pryfynmeth/nanopore_preprocessing.py -i Input/
```

If you wish to include all genomic sites or sites that have coverage in at least one sample, you will first need to create a reference bed file with all possible cpgs:

```bash
modkit motif bed reference.fasta CG 0 1> cg_motifs.bed
```

After creating this file, you can then run the following command to get files that span every CpG:

```bash
python pryfynmeth/nanopore_preprocessing.py -i Input/ -ref cg_motifs.bed
```

If instead you wish to only have CpGs that have coverage in at least one sample, run the following command:

```bash
python pryfynmeth/nanopore_preprocessing.py -i Input/ -ref cg_motifs.bed -reduce
```

---

### Postprocessing with `nanopore_adjust.py`

Once preprocessing is complete, you will need to use the `nanopore_adjust.py` command. For an unknown reason (I have contacted ONT), modkit files come out 1 position out of sync for + strand bases, and the start and end position is the wrong way around for - strand bases. The nanopore_adjust.py command fixes this before the binomial test:

```bash
python pryfynmeth/nanopore_adjust.py -i Input/
```

- `-i` — Input folder (output from Nanopore_Prepare)

# Binomial Test

Perhaps the most important part of this pipeline is performing the binomial test. This uses the same input command for all file types. The metadata false discovery rate (lambda) can be determined by aligning the reads to a lambda genome and determining the percentage of calls that are read as methylated.

```bash
python pryfynmeth/binomial.py -meta metadata.txt -platform nano/illu -i Input_dir -o Binomial_output
```

Arguments:

- `-meta` — An input metadata file that reads the fail rate of calling methylation. An example metadata file can be found [here](https://github.com/C-L-Thomas/PryfynMeth/blob/main/Nanopore_WorkFlow/Example_Nanopore_Metadata.txt)
- `-platform` — nano for Nanopore, illu for Illumina (WGBS)
- `-i` — Input file. This is created either from the Nanopore or Bisulphite pipelines outlined above
- `-o` — Output Directory to be created


# Filtering & Sorting

Once you have run the binomial command, the pipeline becomes the same for all input types. The filtering command 

```bash
python filter.py  -i Binomial_Results/ -f filtered_folder -m methylated_folder -s shared_folder -threshold 10 -revert
```

- `-i` — Input file. This is created from the binomial step
- `-threshold` - The threshold for coverage. Anything below this value will change methylated C's and total reads to 0. It will also change the FDR value to 1.0. Note this can be changed to 0 if a threshold isn't required.
- `-f` — The output folder changing the binomial output according to the threshold value
- `-m` — An output folder that only prints the methylated files (those that have a FDR < 0.05) for each individual sample
- `-s` — An output folder that prints all sites that are methylated in at least 1 sample. Sites which don't pass the binomial / coverage threshold will have methylated reads and coverage as 0 for these files
- `revert` - An output folder which will be the same as -s, with the caveat that 0 values are reverted back to their pre-filtering level. This is explained further below

### Revert Option

The revert option takes the output of -s and reverts values which have failed the binomial (and consequentialy become 0 for methylated and coverage) and reverts them back to their pre filtering stage. The logic of this is that whilst it is beneficial to reduce the number of inputs for differential analyses (as performed by -s) to lessen the effect of multiple testing, by keeping values as 0 you will artificially be increasing the difference between samples and consequentially increase the number of differentially methylated sites. This example has threshold set at 10: 

| Input  | Default | -revert |
| ------------- | ------------- | -|
| 1 / 9 (fail FDR) | 0/0  | 0/0 |
| 1/20 (fail FDR)  | 0/0  | 1/20 |
| 2/20 (pass FDR)  | 2/20  | 2/20 |

Whilst 1/20 vs 2/20 may not produce a differentially methylated site, 0/20 vs 2/20 may. The revert option would take the 0/0 site (which failed FDR) and revert it back to 2/20, making for more stringent differential methylation analysis. 

I find it easiest to run all options (filtered, methylated, subset and revert), which allows you to inspect how many sites proceed for each option, before making a decision for the next step.

# Convert Files for Differential analyses

Once your files have been created, the file step in a standard workflow is to convert them to a format suitable for differential methylation analysis. The only tool that PryfynMeth has currently been adapted to is DSS, but if you have a an alternative package you'd like to use please get in contact.

```bash
python PryfynMeth/pryfynmeth/dss_prepare.py -i selected_folder/ -o DSS_Inputs/
```

- `-i` — Input file. This is created from the filtering step, and can be any of the 4 output folders (based on your desired criteria)
- `-o` — Output file. These files will be read directly into DSS
