This section goes through the tools used and specifies which parameters are flexible (modifiable via `config.yaml`) and which are fixed. All unmentioned parameters are not defined and input/output parameters are not mentioned either. For tools such as `bedtools` and `samtools` that are used for data wrangling, specifications are needless. In a second section there's an overview of the tools with useful links.

## Parameter settings

### Bismark

|   | Parameter  | Type  | Description  |
|---|:---:|:---:|:---:|
| **bismark**  | `--prefix`  | fixed  | Add prefix to output names  |
|  | `--multicore`  | flexible  | Number of cores to use  |
|   | `--temp_dir`  | fixed  | Location where to store temporary files  |
| **deduplicate_bismark**  | `-p`  | fixed  | Specifies if data is Paired-End  |
|   | `-s`  | fixed  | Specifies if data is Single-End  |
| **bismark_methylation_extractor**  | `-p`  | fixed  | Specifies if data is Paired-End  |
|   | `-s`   |  fixed   |  Specifies if data is Single-End   |
|  | `--multicore`  | fixed  | Number of cores to use  |
|   | `--no_overlap`  | fixed  | Avoid double scoring for Paired-End data  |
|   | `--comprehensive`  | fixed  | Merge strand-sepcific info into context-specific info  |
|   | `--bedGraph`  | fixed  | Produce bedGraph file with cytosine position and methylation state  |
|   | `--CX`  | fixed  | Output information from all cytosines irrespective of context  |
|  | `--multicore`  | flexible  | Number of cores to use  |
|  | `--gzip`  | fixed  | Output will be compressed in `gzip` format  |
| **coverage2cytosine**  | `-CX`  | fixed  | Output information from all cytosines irrespective of context  |

### dmrseq

All parameters were set to default.

### FastQC

|   | Parameter  | Type  | Description  |
|---|:---:|:---:|:---:|
| **fastqc**  | `-t`  | flexible  | Number of cores to use  |

### EAGLE-RC

|   | Parameter  | Type  | Description  |
|---|:---:|:---:|:---:|
| **eagle-rc**  | `--ngi`  | fixed  | No genotype information available  |
|   | `--phred64`  | flexible  | PHRED score scale  |
|   | `--paired`  | fixed  | Specifies if data is Paired-End  |
|   | `--bs=3`  | fixed  | Accounts for bisulfite conversion (C-T and G-A are matches)  |

### MultiQC

|   | Parameter  | Type  | Description  |
|---|:---:|:---:|:---:|
| **multiqc**  | `-f`  | fixed  | Overwrites conflicting reports |

### Trim Galore

|   | Parameter  | Type  | Description  |
|---|:---:|:---:|:---:|
| **trim_galore**  | `-q 20`  | fixed  | Default quality threshold |
|   | `--clip_R1`  | flexible  | Cut bases from 5' of R1 |
|   | `--clip_R2`  | flexible  | Cut bases from 5' of R2 |
|   | `--three_prime_clip_R1`  | flexible  | Cut bases from 3' of R1 |
|   | `--three_prime_clip_R2`  | flexible  | Cut bases from 5' of R2 |
|  | `--length 20`  | fixed  | Default length threshold |
|  | `--phred33` | fixed  | PHRED quality score scale |
|   | `--paired`  | fixed  | Specifies if data is Paired-End  |

### qualimap

|   | Parameter  | Type  | Description  |
|---|:---:|:---:|:---:|
| **qualimap**  | `-nt`  | flexible  | Number of cores to use |
|   | `--java-mem-size=4G` | fixed  | Set memory limit to avoid problems with big `bam` files |

## Software references and links

|   | Website  | Paper  | Author(s)  |
|---|:---:|:---:|:---:|
| bedtools  | [🌏](https://bedtools.readthedocs.io/en/latest/)  | [📰](https://doi.org/10.1093/bioinformatics/btq033)  | Quinlan _et al._  |
| Bismark  | [🌏](https://www.bioinformatics.babraham.ac.uk/projects/bismark/)  |  [📰](https://doi.org/10.1093/bioinformatics/btr167)  | Krueger _et al._  |
| dmrseq  | [🌏](https://bioconductor.org/packages/release/bioc/html/dmrseq.html)  | [📰]()  |  Korthauer _et al._ |
| FastQC  | [🌏](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/)  | [📰](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/)  |  Simon Andrews |
| EAGLE-RC  | [🌏](https://github.com/tony-kuo/eagle)  | [📰](https://doi.org/10.1093/bib/bby121)  |  Tony Kuo |
| MultiQC  | [🌏](https://multiqc.info/) | [📰](https://doi.org/10.1093/bioinformatics/btw354)  | Ewels _et al._  |
| samtools  | [🌏](http://www.htslib.org/)  | [📰](https://doi.org/10.1093/bioinformatics/btp352)  | Li _et al._  |
| Trim Galore  | [🌏](https://www.bioinformatics.babraham.ac.uk/projects/trim_galore/)  | [📰](https://www.bioinformatics.babraham.ac.uk/projects/trim_galore/)  | Felix Krueger  |
| qualimap  | [🌏](http://qualimap.bioinfo.cipf.es/)  | [📰](https://doi.org/10.1093/bioinformatics/bts503)  | García-Alcalde _et al._  |

## Wiki index

1. [[Overview | Overview]]
2. [[Input files | Input files]]
3. [[Configuration file | Configuration file]]
4. [[Output structure | Output structure]]
5. [[Running Snakemake | Running Snakemake]]

Advanced information to better understand & modify the workflow:

6. [[Snakefile (rules and relationships) | Snakefile (rules and relationships)]]
7. [[Scripts | Scripts]]
8. **Software and tools**
