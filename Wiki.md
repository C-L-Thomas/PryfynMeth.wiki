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

When studying DNA methylation, one may want to reduce the number of input sites for differential methylation analysis to improve the statistical power of the differential analysis. Reducing the number of tests (input sites / rows) lessens the penalty incurred by corrections for multiple comparisons, thereby increasing the chance of detecting truly differentially methylated sites. In insect species, where large portions of the genome are never methylated, a good way of doing this is by using a binomial test to determine whether the site methylated to remove sites that are never methylated from the differential analysis. For example, in some Nasonia vitripennis studies, this can reduce the
input sites from 33 million to 300,000.

Binomial tests are commonly used in insect methylation studies. However, slight variations to their pipelines can result in differences in the differential result. I wanted to develop a tool that would allow people to easily run many variations of the pipeline flow, so they could determine how each of these variants impact their results. The preprocessing steps are designed to get Nanopore and whole genome bisulphite sequencing files to the point where they are ready for a binomial test. In addition, there are some additional quirks to the different types of input files that need to be ironed out to (explained in the sections below). 

## Whole Genome Bisulphite Sequencing Preprocessing

## Nanopore Preprocessing