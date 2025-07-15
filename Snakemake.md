Why not run the pipeline as a Snakemake to improve efficiency? See below an example Snakemake script with the example contig.yaml file [here](https://github.com/C-L-Thomas/PryfynMeth/blob/main/supplementary/contig.yaml).

```bash
# Define config
configfile: "config.yaml"

# Rule 1: Preprocessing
rule preprocess_nanopore:
    input:
        input_dir = config["input_dir"],
        ref = config["reference_bed"]
    output:
        directory("Methylation_Data")
    shell:
        """
        python /PryfynMeth/pryfynmeth/nanopore_preprocessing.py -i {input.input_dir} -ref {input.ref}
        """

# Rule 2: Adjust methylation data
rule adjust_methylation:
    input:
        "Methylation_Data"
    output:
        directory("adjusted_output")
    shell:
        """
        python /PryfynMeth/pryfynmeth/nanopore_adjust.py -i {input} 
        """

# Rule 3: Run binomial analysis
rule run_binomial:
    input:
        "adjusted_output"
    output:
        directory("Combined_Binomial")
    params:
        meta = config["metadata"]
    shell:
        """
        python /PryfynMeth/pryfynmeth/binomial.py -meta {params.meta} -platform nano -i {input} -o {output}
        """

# Rule 4: Filter results
rule filter_results:
    input:
        "Combined_Binomial"
    output:
        filtered="filtered_folder",
        methylated="methylated_folder",
        shared="shared_folder"
    shell:
        """
        python /PryfynMeth/pryfynmeth/filter.py -i {input} -f {output.filtered} -m {output.methylated} -s {output.shared} -threshold 10 -revert
        """

# Rule 5: Prepare DSS input
rule prepare_dss:
    input:
        "shared_folder"
    output:
        directory("same_rows")
    shell:
        """
        python /PryfynMeth/pryfynmeth/dss_prepare.py -i {input} -o {output}
        """

```