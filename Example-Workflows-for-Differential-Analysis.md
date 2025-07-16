# Nanopore

Using a dataset which compares male and female _Nasonia_ lets examine how each option would change the number of differentially methylated sites. This dataset examines stranded data.

## Preprocessing

Lets start by running each of the different preprocessing options.

```bash
python /PryfynMeth/pryfynmeth/nanopore_preprocessing.py -i Input/ -ref cpgs.bed
```

This command would generate preprocessed output files for each of the input samples, and list the sites which have 0 coverage as 0 (adding these rows). It also generates separate folders based on your different modifications called (currently only supports methylation and hydroxymethylation). In the case of _Nasonia_, it converts the number of input rows from ~ 63 million (including both h and m sites) to the number of methylation sites (hydroxy sites placed in another folder) to ~33 million. 

```bash
python /PryfynMeth/pryfynmeth/nanopore_preprocessing.py -i Input/ -ref cg_motifs.bed
```

To condense this to just sites that have coverage in at least 1 sample, you can run:

```bash
python pryfynmeth/nanopore_preprocessing.py -i Input/ -ref cg_motifs.bed -reduce
```

In the case of _Nasonia_, it converts the number of input rows from ~ 63 million (including both h and m sites) to the number of methylation sites (hydroxy sites placed in another folder) to ~* million. 
