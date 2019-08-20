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

```
output
|-- Bismark
```

The main folder includes one folder per alignment, one deduplication folder (see below) and one extraction folder (see below). Each folder with different a alignment has the following name format: `<SAMPLE_NAME>_<GENOME_ALIGNED>`. So if a folder is called `allopolyploid123_2` it means it contains the alignment of the sample `allopolyploid123` to the genome of the second parental species. 
Each folder includes the following files:

* `1.<SAMPLE_NAME>_R1_val_1_bismark_bt2_PE_report.txt` or `2.<SAMPLE_NAME>_R1_val_1_bismark_bt2_PE_report.txt`

Report about several alignment statistics.

* `1.<SAMPLE_NAME>_R1_val_1_bismark_bt2_pe.bam` or `2.<SAMPLE_NAME>_R1_val_1_bismark_bt2_pe.bam`

File with all the alignment information for all reads in `bam` format.

### Deduplication

```
output
`-- Bismark
    `-- deduplication
```

This folder includes one folder per deduplication with the same name format as the main folder. Each folder includes the following files:

* `1.<SAMPLE_NAME>_R1_val_1_bismark_bt2_pe.deduplicated.bam` or `2.<SAMPLE_NAME>_R1_val_1_bismark_bt2_pe.deduplicated.bam`

File with all duplicate reads removed.

* `1.<SAMPLE_NAME>_R1_val_1_bismark_bt2_pe.deduplicated_sorted.bam` or `2.<SAMPLE_NAME>_R1_val_1_bismark_bt2_pe.deduplicated_sorted.bam`
 
File with all duplicate reads removed and sorted by position.

* `1.<SAMPLE_NAME>_R1_val_1_bismark_bt2_pe.deduplication_report.txt` or `2.<SAMPLE_NAME>_R1_val_1_bismark_bt2_pe.deduplication_report.txt`

Report about deduplication statistics.

### Extraction

```
output
`-- Bismark
    `-- extraction
```

This folder includes one folder per extraction with a similar name format as the main folder. The only differences are: 1) the folder for parent species ends with `p1` or `p2` depending on the parent and 2) the folder for allopolyploids ending with `12` include merged information between folders `1` and `2`. The reason of this merge is to simplify steps downstream. The prefixes of the files in these folders varies depending on which steps were run upstream and the type of data (SE or PE). Each folder (besides the folders ending in `12`) have the following files:

* `<VARYING_PREFIX>.deduplicated.M-bias.txt`

File with information about methylation bias (M-bias) in the reads.

* `<VARYING_PREFIX>.deduplicated.bedGraph.gz`

File with cytosine methylation percentage in `bedGraph` format.

* `<VARYING_PREFIX>.deduplicated.bismark.cov.gz`

File with cytosine methylation percentage and amount of methylated/unmethylated reads in `cov` format.

* `<VARYING_PREFIX>.deduplicated_splitting_report.txt`

Report about methylation extraction statistics.

* `CpG_<VARYING_PREFIX>.deduplicated.txt`
* `CHG_<VARYING_PREFIX>.deduplicated.txt`
* `CHH_<VARYING_PREFIX>.deduplicated.txt`

Context specific methylation information. More info about those files can be found [here](https://rawgit.com/FelixKrueger/Bismark/master/Docs/Bismark_User_Guide.html#iii-bismark-methylation-extractor) (Appendix III: "Bismark Methylation Extractor", paragraph OUTPUT).

* `<VARYING_PREFIX>.CX_report.txt`

This file has information about methylation status of all cytosines in the species' genome. You can find more details about the content of the file [here](https://rawgit.com/FelixKrueger/Bismark/master/Docs/Bismark_User_Guide.html#iii-bismark-methylation-extractor) (Section 3, paragraph IV: "Bismark methylation extractor"). 

## Bisulfite Genome

```
output
`-- Bisulfite_Genome
```

This file has all the information about virtual bisulfite conversion of the species' genomes. 

## DMR analysis

### Context separation

```
output
`-- DMR_analysis
    `-- context_separation
```

This folder has three subfolders: `parent1`, `parent2`, `allopolyploid`. Each folder includes the following files:

* `<SAMPLE_NAME>_CG.cov`
* `<SAMPLE_NAME>_CHG.cov`
* `<SAMPLE_NAME>_CHH.cov`

Each one of these files has context specific information about all cytosines having at least 1 read covering it. The format of this file is the standard `cov`, the columns are as follows: 
```
chromosome      start      end        methylation %         methylated reads          unmethylated reads
```

### dmrseq

```
output
`-- DMR_analysis
    `-- dmrseq
```

This folder has three context-specific subfolders: `CG_context`, `CHG_context` and `CHH_context`.

## FastQC

## FASTQ trimmed

## MultiQC

## Qualimap

## Read sorting