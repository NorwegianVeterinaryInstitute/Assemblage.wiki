# Information
This track utilize regular paired-end Illumina reads to generate draft assemblies for prokaryotic organisms.
First, the reads are quality-controlled with FastQC and MultiQC, followed by trimming with Trim-Galore. The reads are also contamination-checked with Kraken2. Then, the reads are downsampled to a user-defined coverage level using Rasusa, followed by a new round of FastQC and MultiQC. Then, the subsampled and trimmed reads are assembled using Unicycler. Coverage is calculated by mapping the reads to their respective assemblies, and Quast is used for general quality metrics of each assembly. Lastly, an html report is generated which report the various statistics in a neat way.

# How to run
The pipeline is executed by referring to the `main.nf` file in the `Assemblage` directory. 

```
nextflow run Assemblage/main.nf --track draft --input samplesheet.csv --genome_size 5500000 --out_dir assemblage --kraken_db kraken_db_path -profile apptainer -work-dir $USERWORK/assemblage -c path_to_config
```

# Parameters
Blabla