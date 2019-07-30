## Welcome

Welcome to the ARPEGGIO wiki! Here you can find a step-by-step guide on how to set up ARPEGGIO. Please use the sidebar to find details about different steps required to run ARPEGGIO.

## Quick install

To use ARPEGGIO you need to [install Snakemake via Conda](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html). Once everything is set up, run the following commands to clone the ARPEGGIO repository to your computer and create a conda environment with all the tools needed to run the analyses in the workflow. 
(**Note: the first time might take a while**)

```
git clone https://github.com/supermaxiste/ARPEGGIO            # clone repository
cd ARPEGGIO
conda install conda-build                                     # install conda-build tool
conda build eagle                                             # build EAGLE-RC locally
conda env create --name ARPEGGIO -f envs/environment.yaml     # create environment called ARPEGGIO
conda install -n ARPEGGIO --use-local eagle                   # add EAGLE-RC to ARPEGGIO environment
```

## Quick start

Once everything is installed, to run the ARPEGGIO workflow use the following commands (in the ARPEGGIO folder):

```
conda activate ARPEGGIO
snakemake
```

## Setup, run and understand ARPEGGIO

Basic steps to run & get an idea of the workflow:

1. [[Overview | Overview]]
2. [[Input files | Input files]]
3. [[Configuration file | Configuration file]]
4. [[Output structure | Output structure]]

Advanced information to better understand & modify the workflow:

4. [[Snakefile (rules and relationships) | Snakefile (rules and relationships)]]
5. [[Scripts | Scripts]]
6. [[Software and tools | Software and tools]]