# Information
This track utilize regular paired-end Illumina reads to generate draft assemblies for prokaryotic organisms.
First, the reads are quality-controlled with FastQC and MultiQC, followed by trimming with Trim-Galore. The reads are also contamination-checked with Kraken2. Then, the reads are downsampled to a user-defined coverage level using Rasusa, followed by a new round of FastQC and MultiQC. Then, the subsampled and trimmed reads are assembled using Unicycler. Coverage is calculated by mapping the reads to their respective assemblies, and Quast is used for general quality metrics of each assembly. Lastly, an html report is generated which report the various statistics in a neat way.

# How to run
The pipeline is executed by referring to the `main.nf` file in the `Assemblage` directory. 

```
nextflow run Assemblage/main.nf --track draft --input samplesheet.csv --genome_size 5500000 --out_dir assemblage --kraken_db kraken_db_path -profile apptainer -work-dir $USERWORK/assemblage -c path_to_config
```

# Parameters
<pre>
<b>Input and output</b>
<b>--input</b>:                      Input csv file
<b>--out_dir</b>:                    Output directory name

<b>Tool-specific parameters</b>
<b>--phred_score</b>:                Minimum phred score value for trimming, default: 15
<b>--error_rate</b>:                 Maximum allowed error rate, default: 0.1
<b>--minlength</b>:                  Minimum read length after trimming, default: 20
<b>--kraken_db</b>:                  Path to a kraken2 database directory, mandatory option
<b>--output_trimmed_reads</b>:       Use to output the trimmed reads in the output directory
<b>--output_kraken_reports</b>:      Use to output the kraken2 reports
<b>--genome_size</b>:                Estimated genome size of the organism, used to calculate relative coverage
<b>--coverage</b>:                   Target coverage for the subsampling
<b>--output_subsampled_reads</b>:    Use to output the subsampled reads
<b>--unicycler_mode</b>:             Specify the mode used in Unicycler, default: normal
<b>--min_contig_len</b>:             Minimum contig length in Unicycler, default: 500
<b>--depth_filter</b>:               Depth filter used in Unicycler, default: 0.25
<b>--output_bam</b>:                 Use to output BAM files from mapping
<b>--output_coverage_reports</b>:    Use to output coverage reports
</pre>