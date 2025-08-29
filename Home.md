# Overview

Invertebrate methylation data is handled differently than mammalian methylation data because they posses low-methylation levels. As a consequence, false positive methylation calls can quickly accumulate. In addition, low coverage, noisy signal and weak methylation patterns contribute to falsely calling methylation. A binomial test can help filter out CpGs that appear methylated by chance due to model overconfidence or noise. This can also reduce the number of input sites for differential methylation analysis to improve the statistical power of the differential analysis. Reducing the number of tests (input sites / rows) lessens the penalty incurred by corrections for multiple comparisons, thereby increasing the chance of detecting truly differentially methylated sites. In insect species, where large portions of the genome are never methylated, a good way of doing this is by using a binomial test to determine whether the site methylated to remove sites that are never methylated from the differential analysis. For example, in an example Nasonia vitripennis study, this can reduce the input sites from 33 million to 300,000.

Binomial tests are commonly used in insect methylation studies. However, slight variations to their pipelines can result in differences in the differential result. I wanted to develop a tool that would allow people to easily run many variations of the pipeline flow, so they could determine how each of these variants impact their results. The preprocessing steps are designed to get Nanopore and whole genome bisulphite sequencing files to the point where they are ready for a binomial test. In addition, there are some additional quirks to the different types of input files that need to be ironed out to (explained in the sections below). 

PryfynMeth is a set of scripts that are designed to streamline the steps between methylation read alignment and differential methylation analysis in invertebrate systems. The main features of the PryfynMeth pipeline are to prepare the files for a binomial test, performing the binomial test, filtering the results based on coverage and methylation status, and getting the files into the correct format for differential methylation analysis. 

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
This pipeline can handle [Nanopore](https://github.com/C-L-Thomas/PryfynMeth/wiki/1.-Nanopore-Workflow) stranded data, Whole Genome Bisulphite Sequenceing [Stranded](https://github.com/C-L-Thomas/PryfynMeth/wiki/2.-Stranded-WGBS-Workflow) data and Whole Genome Bisulphite Sequenceing [Destranded](https://github.com/C-L-Thomas/PryfynMeth/wiki/3.-Detranded-WGBS-Workflow). However, with each data type there is some preprocessing required to get the data ready for a binonial test. The `nanopore_preprocessing.py` and `bisulphite_preprocessing.py` commands do exactly this, whilst allowing the user to determine the number of input sites they desire (eg. whole genome, sites with coverage, or sites which have coverage in at least one sample).

# Binomial Test

To determine whether an individual site is methylated in whole genome methylation sequencing, it's common practice to assess if the observed methylation level is significantly higher than what would be expected by chance. This is typically done by comparing the observed methylation proportion to a statistical threshold, often using a binomial test. In whole genome bisulphite sequencing and Nanopore sequencing, this threshold is determined by the percentage methylation found in lambda spiked DNA. To identify methylated sites, you can use the `binomial.py` command. 

# Filtering & Sorting

Once the binomial command has been performed, you can filter based on your desired coverage, and generate output folders which possess your full binomial results (with coverage applied), a folder of sites which are methylated for each site, and a folder for sites which will be filtered for sites which are methylated in at least one sample. We also add the option to revert the shared sites back to their pre coverage levels to prevent downstream methylation analyses from being inflated (and artificially increasing the number of differentially methylated sites). An explanation of this revert function is below. This example has threshold set at 10: 

| Input  | Default | -revert |
| ------------- | ------------- | -|
| 1 / 9 (fail FDR) | 0/0  | 0/0 |
| 1/20 (fail FDR)  | 0/0  | 1/20 |
| 2/20 (pass FDR)  | 2/20  | 2/20 |

Whilst 1/20 vs 2/20 may not produce a differentially methylated site, 0/20 vs 2/20 may. The revert option would take the 0/0 site (which failed FDR) and revert it back to 2/20, making for more stringent differential methylation analysis. 

# Formatting for Differential Methylation

We have the dss_prepare.py command to make any of the output files from the filter step compatible with the DSS differential methylation tool. Further tools will be added in future.

# Example Decision Tree
To illustrate how the decisions in the preprocessing and filtering steps can have an influence on the output number of differentially methylated sites, we use the example below comparing differential methylation in Nasonia.

![](https://github.com/C-L-Thomas/PryfynMeth/blob/main/supplementary/Example_Decision_Tree.png)
