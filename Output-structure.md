The full output of ARPEGGIO is quite a maze, so here you can find a "map" to guide you to what you're looking for. This section goes through each one of the folders in alphabetical order.

## Output overview
```
output
|-- Bismark
|   |-- deduplication
|   |-- extraction
|-- Bisulfite_Genome
|-- DMR_analysis
|   |-- context_separation
|   `-- dmrseq
|       |-- CG_context
|       |-- CHG_context
|       `-- CHH_context
|-- FastQC
|-- FASTQtrimmed
|-- logs
|-- MultiQC
|   |-- multiqc_data
|   `-- multiqc_report.html
|-- qualimap
`-- read_sorting
```

## Bismark

### Main folder

The main folder includes one folder per alignment, one deduplication folder (see below) and one extraction folder (see below). Each folder with different a alignment has the following name format: `<SAMPLE_NAME>_<GENOME_ALIGNED>`. So if a folder is called `allopolyploid123_2` it means it contains the alignment of the sample `allopolyploid123` to the genome of the second parental species. 
Each folder includes the following files:

* `1.<SAMPLE_NAME>_R1_val_1_bismark_bt2_PE_report.txt` or `2.<SAMPLE_NAME>_R1_val_1_bismark_bt2_PE_report.txt` and
* `1.<SAMPLE_NAME>_R1_val_1_bismark_bt2_pe.bam` or `2.<SAMPLE_NAME>_R1_val_1_bismark_bt2_pe.bam`

The first one is a report in `txt` format about different alignment statistics while the second one is the alignment file in `bam` format with all the alignment information for all reads.

### Deduplication

This folder includes one folder per deduplication with the same name format as the main folder. Each folder includes the following files:

* `1.<SAMPLE_NAME>_R1_val_1_bismark_bt2_pe.deduplicated.bam` or `2.<SAMPLE_NAME>_R1_val_1_bismark_bt2_pe.deduplicated.bam`
* `1.<SAMPLE_NAME>_R1_val_1_bismark_bt2_pe.deduplicated_sorted.bam` or `2.<SAMPLE_NAME>_R1_val_1_bismark_bt2_pe.deduplicated_sorted.bam`
* `1.<SAMPLE_NAME>_R1_val_1_bismark_bt2_pe.deduplication_report.txt` or `2.<SAMPLE_NAME>_R1_val_1_bismark_bt2_pe.deduplication_report.txt`

The first file is a `bam` file with all duplicate reads removed and its sorted version (by position) is the second file. The third file is a report in `txt` format about deduplication statistics.

### Extraction

This folder includes one folder per extraction with a similar name format as the main folder. The only differences are: 1) the folder for parent species ends with `p1` or `p2` depending on the parent and 2) the folder for allopolyploids ending with `12` include merged information between folders `1` and `2`. The reason of this merge is to simply steps downstream. Each folder includes the following file:

* `<SAMPLE_NAME>.CX_report.txt`

This file has information about methylation status of all cytosines in the species' genome. You can find more details about the content of the file [here](https://rawgit.com/FelixKrueger/Bismark/master/Docs/Bismark_User_Guide.html#iii-bismark-methylation-extractor) (Section 3, paragraph IV: "Bismark methylation extractor"). 

## Bisulfite Genome

This file has all the information about virtual bisulfite conversion of the species' genomes. 

## DMR analysis

### Context separation

This folder has three subfolders: `parent1`, `parent2`, `allopolyploid`. Each folder includes the following files:

* `<SAMPLE_NAME>_CG.cov`
* `<SAMPLE_NAME>_CHG.cov`
* `<SAMPLE_NAME>_CHH.cov`

Each one of these files has context specific information about all cytosines having at least 1 read covering it.

### dmrseq



## FastQC

## FASTQ trimmed

## MultiQC

## Qualimap

## Read sorting