Three input files are needed to run ARPEGGIO:

### 1) Compressed Fastq files

These files must be coming from Whole-Genome Bisulfite Sequencing and can be either paired-end (PE) or single-end (SE). All the files need to be named in a specific format:
* For PE reads: `<SAMPLE-NAME>_<PAIR_1>.<RAW_DATA_EXTENSION>.gz` and `<SAMPLE-NAME>_<PAIR_2>.<RAW_DATA_EXTENSION>.gz`. By default those are set to `<SAMPLE-NAME>_R1.fastq.gz` and `<SAMPLE-NAME>_R2.fastq.gz`.
* For SE reads: `<SAMPLE-NAME>.<RAW_DATA_EXTENSION>.gz`. By default this is set to `<SAMPLE-NAME>.fastq.gz`.

The default naming for files can be changed in the `config.yaml` file but the format **MUST** be followed.

### 2) metadata file

This file has 3 columns: `name`, `type` and `origin`.

* The `name` column includes the sample names prefixes found in the compressed fastq files. For example: with the PE file `parent1_R1.fastq.gz`, the name column will include `parent1`.
* The `type` column specifies whether the reads are PE or SE.
* The `origin` column has three different levels: `parent1`, `parent2` and `allopolyploid`. The first two specify whether the sample comes from one or the other parental species, while the third specifies that the sample is from the allopolyploid species.

### 3) Genome assemblies

Genome assemblies from the two parental species are required.

### Important notes

ARPEGGIO needs at least **two** samples from each one of the levels in origin: at least two sequenced `parent1`, at least two sequenced `parent2` and at least two sequenced `allopolyploid`. 
If, for any reason, only one sample is available for a level: duplicating the sample is the only way to run ARPEGGIO. We strongly recommend having two samples per level given that statistics are more accurate and meaningful.