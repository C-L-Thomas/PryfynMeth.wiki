# Sample Combine

For methylation analyses, I like to combine all the reads for particular condition (eg. sex, developmental stage) and look at sites that are exclusive for particular conditions. As sites that have low coverage can be discarded in individual samples, I like to pool all replicates for the condition and have an overview. This requires a metadata file in [this format](https://github.com/C-L-Thomas/PryfynMeth/blob/main/Condition_Summaries/combine_metadata.txt). Whilst the following pipeline is for WGBS, note it is functional for Nanopore (remember to use Nanopore adjust):

```
python PryfynMeth/pryfynmeth/bisulphite_preprocessing.py -i Input -o all_Input -type stranded --output_type all
```
```
python sample_combine.py -i Input/ -m combine_metadata.txt -o combined_dir/ -t illu
```

`-i` - Output from bisulphite_preprocessing.py

`-m` - metadata file (example [here](https://github.com/C-L-Thomas/PryfynMeth/blob/main/Condition_Summaries/combine_metadata.txt))

`-o` - Output folder

`-t` - illu for Illumina, nano for Nanopore

```
python PryfynMeth/pryfynmeth/binomial.py -meta metadata.txt -platform illu -i combined_dir -o Combined_Binomial/
```

```
python PryfynMeth/pryfynmeth/filter.py  -i Combined_Binomial/ -f filtered_folder -m methylated_folder -s shared_folder -threshold 10
```

# Condition mean

condition_cpg_mean.py takes an input [metadata](https://github.com/C-L-Thomas/PryfynMeth/blob/main/Condition_Summaries/Condition_Metadata.txt) file with your sample conditions, and gives a mean (and SE) for each sites methylation. The output is a file with each CpG with each conditions mean and SE. It is advised the -f folder from filter.py is used as the input.

```
python3 pryfynmeth/condition_cpg_mean.py -i input_folder -meta condition_metadata.txt -o filename.tsv -g gene_info.txt
```

# PCA

To generate a PCA of your outputs, you can run the following command:

python pca2.py \
  -i Input_Folder \
  --glob "*.txt" \
  --scale \
  --min-samples 3 \
  --impute mean \
  --metadata metadata.txt \
  --metadata-delimiter "\t" \
  --metadata-sample-col sample \
  --metadata-condition-col condition \
  --annotate-samples

`-i` - Input folder (eg. Input for your Differential Methylation)

`--glob` - Suffix of input file types

`--scale ` - 

`-metadata` - metadata file (example [here](https://github.com/C-L-Thomas/PryfynMeth/blob/main/Condition_Summaries/combine_metadata.txt))

`-metadata-delimiter` - Metadata Separation Type

`--metadata-sample-col` - Input file column name within metadata table

`--metadata-condition-col` - Condition column name within metadata table

`--annotate-samples` - Option to Annotate Each PCA plot