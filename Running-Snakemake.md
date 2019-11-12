Snakemake uses by default all the available cores/threads in a machine, so in addition to the `config.yaml` settings, the user should also use the `-j` or `--cores` parameter in snakemake to set an upper limit on the cores/threads used. To run Snakemake with 1 core, use:

```
snakemake --use-conda -j 1
```
or
```
snakemake --use-conda --cores 1
```

If you're unsure about having set up everything correctly, try a dry run. Dry runs show only the rules that are planned to be ran:

```
snakemake -n
```

If you're getting a list of rules starting with `Job counts` settings are fine.

## Next section 

6. [[Snakefile (rules and relationships) | Snakefile (rules and relationships)]]

## Wiki index

Basic steps to run & get an idea of the workflow:

1. [[Overview | Overview]]
2. [[Input files | Input files]]
3. [[Configuration file | Configuration file]]
4. [[Output structure | Output structure]]
5. **Running Snakemake**

Advanced information to better understand & modify the workflow:

6. [[Snakefile (rules and relationships) | Snakefile (rules and relationships)]]
7. [[Scripts | Scripts]]
8. [[Software and tools | Software and tools]]