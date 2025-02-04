# Subworkflows
Subworkflows are smaller workflows that are optional to run with either of the assembly tracks in Assemblage.
These can be run by specifying their specific parameter in the nextflow run.

## Ellipsis

![](https://github.com/NorwegianVeterinaryInstitute/Assemblage/blob/main/img/ellipsis_logo.png)

Ellipsis is a genome characterization workflow, focusing on resistance, virulence, plasmids, and annotation. 
The workflow identifies which contigs are part of the chromosome, and which are likely to be plasmids. 
Further, it will provide data per replicon identified, which makes it easy to see where in the genome a specific gene is located.
This is especially powerful when coupled with the hybrid assembly main workflow, as you are likely to work with complete genomes.

### How to run
Add the parameter `--ellipsis` to either main workflow in Assemblage.

You also need to provide a csv file containing the paths to the databases used in Ellipsis with the `--databases` parameter.
This file need to have the headers `name` and `path`, and each row represents each of these databases:

```
name,path
resfinder,path_to_resfinder_db
virulencefinder,path_to_virulencefinder_db
plasmidfinder,path_to_plasmidfinder_db
mobsuite,path_to_mobsuite_db
bakta,path_to_bakta_db
```

If any of the names are wrong or if any of the paths doesn't exist, the run will be terminated with an error message stating where the error is.

A species parameter also need to be supplied, e.g. `--species "'Escherichia coli'"`. Notice the extra `''` in the command, this is because VirulenceFinder will not recognize the parameter from nextflow if not wrapped in double and single quotes.