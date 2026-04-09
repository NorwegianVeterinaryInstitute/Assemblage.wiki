![](https://github.com/NorwegianVeterinaryInstitute/Assemblage/blob/main/img/assemblage_logo.png)

## Overview
Assemblage is a nextflow pipeline for generating prokaryotic genome assemblies. The pipeline has three tracks depending on the users data availability: draft genome assembly, hybrid genome assembly, and long read genome assembly. The draft genome assembly utilize regular Illumina reads to generate draft assemblies, which is one of the most common assembly types. Further, the hybrid genome assembly track utilize Illumina and Nanopore reads to generate hybrid assemblies, maximising the use of both data types to gain optimal complete genomes. The third track, long read genome assembly, utilize the power of high-quality nanopore reads to generate long-read genome assemblies, with Illumina read correction. The draft- and hybrid genome assembly tracks use Unicycler or SPAdes as the assembler. However, the long-read genome assembly track utilize the workflow Ryan Wick has developed, [Autocycler](https://github.com/rrwick/Autocycler). Here, consensus assemblies are generated from several assemblies created by different assemblers, effectively eliminating assembler bias. In Assemblage, the autocycler workflow is packaged in a Nextflow framework, making it easy for users to utilize the power of autocycler to generate complete assemblies with minimal hassle. 

## Dependencies
The pipeline has been developed with Nextflow v. 25.04.7, run with Java v. 21.0.2.
All software used in the pipeline is available through images automatically downloaded by Nextflow.

## Wiki pages
The following wiki pages are available:
- [Input generation](https://github.com/NorwegianVeterinaryInstitute/Assemblage/wiki/Input-generation)
  - Documentation on how to generate the input samplesheet
- [Draft genome assembly track](https://github.com/NorwegianVeterinaryInstitute/Assemblage/wiki/1.-Draft-genome-assembly-track)
  - Documentation for the draft genome assembly track
- [Hybrid genome assembly track](https://github.com/NorwegianVeterinaryInstitute/Assemblage/wiki/2.-Hybrid-genome-assembly-track)
  - Documentation for the hybrid genome assembly track
- [Long-read genome assembly track](https://github.com/NorwegianVeterinaryInstitute/Assemblage/wiki/3.-Long%E2%80%90read-assembly-track)
  - Documentation for the long-read genome assembly track
- [Subworkflows](https://github.com/NorwegianVeterinaryInstitute/Assemblage/wiki/4.-Subworkflows)
  - Documentation for available subworkflows, such as Ellipsis
- [Saga users information](https://github.com/NorwegianVeterinaryInstitute/Assemblage/wiki/Saga-Users)
  - Information for users on the Saga cluster