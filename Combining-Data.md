You may wish to combine all reads that share a particular phenotype to observe sites that are methylated in that phenotype. The PryfynMeth combine_samples.py command is designed to allow you to do just that. The explainer below outlines the pipleines you would use to do this for both Nanopore and bisulphite data.

# Nanopore Combine

# WGBS Combine
Run the preprocessing:

```bash
python pryfynmeth/bisulphite_preprocessing.py -i Input -o all_Input -type stranded / destranded --output_type all, coverage or shared 
```

NOTE: Details, arguements and variations can be found on the home wiki page

Run the combine_sample.py command:

```bash
python sample_combine.py -i all_Input/ -m combine_metadata.txt -o combined_dir/ -t illu
```

Arguements:

- `-i` — Input folder: Outout from bisulphite_preproccessing.py
- `-m` — metadata file stating the samples to be combined. Example found [here](https://github.com/C-L-Thomas/PryfynMeth/blob/main/Condition_Summaries/combine_metadata.txt)
- `-o` — Output folder: Combined Files
- `-t` - illu for WGBS

Then you can perform the binomial test to estalish if sites are methylated. You'll need an input metadata file which averages the lambda for all conditions:

```bash
python binomial.py -meta metadata.txt -platform illu -i combine_dir/ -o Combined_Binomial/
```

Finally the filtering. Your -m folder will contain the methylated reads for each condition

```bash
python filter.py  -i Methylation_Binomial/ -f filtered_folder -m methylated_folder -s shared_folder -threshold 10
```