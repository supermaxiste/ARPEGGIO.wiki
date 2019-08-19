## Welcome

Welcome to the ARPEGGIO wiki! Here you can find a step-by-step guide on how to set up ARPEGGIO. Please use the sidebar to find details about different steps required to run ARPEGGIO.

## Quick install & start

To use ARPEGGIO you need to [install Snakemake via Conda](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html) and [install EAGLE via Github](https://github.com/tony-kuo/eagle). Once everything is set up, you just need to specify to path to `eagle-rc` in `config.yaml`. Once that's done, run the following commands to clone the ARPEGGIO repository to your computer and run the workflow.
(**Note: the first time might take a while to create the environments**)

```
git clone https://github.com/supermaxiste/ARPEGGIO
cd ARPEGGIO
snakemake --use-conda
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