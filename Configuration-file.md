## General

The configuration file includes all the details about how the data will be analysed: output folder, parameters for different tools and paths to important files/tools. This file is in YAML format, which basically means it's easy to read and interpret for a human. When modifying the config file, note the following:

1) All elements in the configuration file must be filled in with **no empty variables/details**
2) Paths in this configuration file must be **absolute or relative to the Snakefile location**
3) The config file is **ordered according to the order in the workflow**: quality control, trimming, aligning, sorting and statistical analysis
4) Take some time to **read and understand all the parameters** in this config file to be able to use it correctly

## Parameters in the config file

### GENERAL PARAMETERS:

* `OUTPUT`: path to output folder
* `METADATA`: path to metadata file
* `IS_PAIRED`: set to TRUE if data is paired-end
* `DOCKER_IMAGE`: link to the docker image used to run ARPEGGIO with Singularity (**NOT** to modify)

### CONDITIONAL RULES

This set of parameters allows you to run just a part of the workflow instead of everything (from the top). Some steps of the workflow are mandatory while others are optional. The mandatory steps, if set to `False`, do not allow for downstream mandatory steps to be set to `True`, unless the output of the mandatory step exists and has the correct folder structure and filename format. This means that you can skip a mandatory step only if you plan on stopping your analysis there.

* `RUN_TRIMMING`: OPTIONAL, do you want to trim your reads?
* `GENOME_PREPARATION`: OPTIONAL, do you want to prepare your genome for Bismark? (must be done the first time)
* `RUN_BISMARK`: MANDATORY, do you want to align, deduplicate and extract methylation info with Bismark?
* `RUN_READ_SORTING`: MANDATORY, do you want to perform read-sorting on allopolyploid data?
* `RUN_DMR_ANALYSIS`: MANDATORY, do you want to look for Differentially Methylated Regions (DMRs) in your samples?
* `RUN_DOWNSTREAM`: OPTIONAL, do you want to obtain a list of genes encompassing your DMRs?

### SPECIAL MODES

* `POLYPLOID_ONLY`: set to TRUE is you're planning on comparing polyploid species from two different conditions
* `DIPLOID_ONLY`: set to TRUE is you're planning on comparing diploid species from two different conditions

### CONVERSION CHECK

* `CONTROL_GENOME`: path to the genome assembly used to check conversion efficiency (usually Lambda genome or Chloroplast genome)

### QUALITY CONTROL

* `RAW_DATA`: path to the raw data folder
* `PAIR_1`: suffix for the first pair for PE reads.
* `PAIR_2`: suffix for the second pair for PE reads.
* `RAW_DATA_EXTENSION`: extension for raw data files (usually either `fq` or `fastq`)

### TRIMMING

TRIM: do you want to trim your reads? If set to False, the following parameters will be ignored (do **NOT** set them to zero, instead leave them as per default).

* `TRIM_5_ONLY`: set to TRUE if you're planning on trimming only on the 5' side
* `CLIP_5_R1`: how many bases to trim in the 5' side of the first pair (if PE) or in the 5' side of SE reads
* `CLIP_5_R2`: how many bases to trim in the 5' side of the second pair (only for PE)
* `TRIM_3_ONLY`: set to TRUE if you're planning on trimming only on the 3' side
* `CLIP_3_R1`: how many bases to trim in the 3' side of the first pair (if PE) or in the 5' side of SE reads
* `CLIP_3_R2`: how many bases to trim in the 5' side of the second pair (only for PE)

### ALIGNMENT

* `GENOME_PARENT_1`: path to folder of the assembly of first parent species
* `GENOME_PARENT_2`: path to folder of the assembly of second parent species

* `UNFINISHED_GENOME`: set to `TRUE` if the assembly used has thousands of scaffolds. If set to `FALSE` with an assembly with many scaffolds, it might cause errors.

### READ SORTING

* `PHRED_SCORE_64`: set to TRUE if the PHRED score is in the 64 scale
* `ASSEMBLY_PARENT_1`: path to the assembly of first parent species
* `ASSEMBLY_PARENT_2`: path to the assembly of second parent species

### DMR ANALYSIS

* `ONLY_CG_CONTEXT`: set to TRUE to analyse CpG context only

### DOWNSTREAM ANALYSIS

* `ANNOTATION_PARENT_1`: path to annotation file of first parent species
* `ANNOTATION_PARENT_2`: path to annotation file of second parent species

For the next parameter, the information required can be found in the 9th column of the annotation file (attributes). In this column there should be a geneID string such as ID=AT123456 (the string in this case is "ID"). Please specify the geneID string for each parent! Common strings include: ID, geneID, gene.
GENE_ID_PARENT_1: geneID string for first parent species
GENE_ID_PARENT_2: geneID string for second parent species

## Next section

4. [[Running Snakemake | Running Snakemake]]

## Wiki index

Basic steps to run & get an idea of the workflow:

1. [[Overview | Overview]]
2. [[Input files | Input files]]
3. **Configuration file**
4. [[Running Snakemake | Running Snakemake]]
5. [[Output structure | Output structure]]

Advanced information to better understand & modify the workflow:

6. [[Snakefile (rules and relationships) | Snakefile (rules and relationships)]]
7. [[Scripts | Scripts]]
8. [[Software and tools | Software and tools]]