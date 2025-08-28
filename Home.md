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


# Binomial Test

To determine whether an individual site is methylated in whole genome methylation sequencing, it's common practice to assess if the observed methylation level is significantly higher than what would be expected by chance. This is typically done by comparing the observed methylation proportion to a statistical threshold, often using a binomial test. In whole genome bisulphite sequencing and Nanopore sequencing, this threshold is determined by the percentage methylation found in lambda spiked DNA. To identify methylated sites, you can use the `binomial.py` command. 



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

