Three input files are needed to run ARPEGGIO:

### 1) Compressed Fastq files

These files must be coming from Whole-Genome Bisulfite Sequencing and can be either paired-end (PE) or single-end (SE). All the files need to be named in a specific format:
* For PE reads:  
    * `<SAMPLE-NAME>_<PAIR_1>.<RAW_DATA_EXTENSION>.gz` and  
    * `<SAMPLE-NAME>_<PAIR_2>.<RAW_DATA_EXTENSION>.gz`.  

By default those are set to `<SAMPLE-NAME>_R1.fastq.gz` and `<SAMPLE-NAME>_R2.fastq.gz`.
* For SE reads: `<SAMPLE-NAME>.<RAW_DATA_EXTENSION>.gz`.  
 
By default this is set to `<SAMPLE-NAME>.fastq.gz`.

The default naming for files can be changed in the `config.yaml` file but the format **MUST** be followed.

### 2) metadata file

This file has 4 columns: `name`, `type`, `origin` and `condition`.

* The `name` column includes the sample names prefixes found in the compressed fastq files. For example: with the PE file `parent1_R1.fastq.gz`, the name column will include `parent1`.
* The `type` column specifies whether the reads are PE or SE.
* The `origin` column has three different levels: `parent1`, `parent2` and `allopolyploid`. The first two specify whether the sample comes from one or the other parental species, while the third specifies that the sample is from the allopolyploid species.
* The `condition` column specifies the condition for a given sample. There can only be two conditions: `A` and `B`. Any other letter or naming will not work with ARPEGGIO.

### 3) Genome assemblies

Genome assemblies from the two parental species are required and it's recommended to have **different chromosome/scaffold names** between the two.

### Important notes

ARPEGGIO needs at least **two** samples from each one of the levels in origin. For example, in the case where we would like to compare a polyploid to its two parental species: at least two sequenced `parent1`, at least two sequenced `parent2` and at least two sequenced `allopolyploid` are needed. 
If, for any reason, only one sample is available for a level: duplicating the sample is the only way to run ARPEGGIO. We strongly recommend having two samples per level given that statistics are more accurate and meaningful.


## Next section

3. [[Configuration file | Configuration file]]

## Wiki index

Basic steps to run & get an idea of the workflow:

1. [[Overview | Overview]]
2. **Input files**
3. [[Configuration file | Configuration file]]
4. [[Running Snakemake | Running Snakemake]]
5. [[Output structure | Output structure]]

Advanced information to better understand & modify the workflow:

6. [[Snakefile (rules and relationships) | Snakefile (rules and relationships)]]
7. [[Scripts | Scripts]]
8. [[Software and tools | Software and tools]]