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
        touch("preprocess_complete.txt")
    shell:
        """
        python /PryfynMeth/pryfynmeth/nanopore_preprocessing.py -i {input.input_dir} -ref {input.ref}
        touch {output}
        """

# Rule 2: Adjust methylation data
rule adjust_methylation:
    input:
        "preprocess_complete.txt"
    output:
        touch("adjustment_complete.txt")
    shell:
        """
        python /PryfynMeth/pryfynmeth/nanopore_adjust.py -i Methylation_Data/
        touch {output}
        """

# Rule 3: Run binomial analysis
rule run_binomial:
    input:
        "adjustment_complete.txt"
    output:
        directory("Combined_Binomial")
    params:
        meta = config["metadata"]
    shell:
        """
        python /PryfynMeth/pryfynmeth/binomial.py -meta {params.meta} -platform nano -i adjusted_output -o {output}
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
        "same_rows/"
    shell:
        """
        python /PryfynMeth/pryfynmeth/dss_prepare.py -i {input} -o {output}
        """

```