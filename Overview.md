The PALEOMIX pipeline is a set of free and open-source pipelines and tools designed to enable the rapid processing of Next Generation Sequencing (NGS) data, starting from de-multiplexed reads from one or more samples, through sequence processing and alignment, and ending with genotyping, phylogenetic inference on the samples, as well as metagenomic analysis of the samples. The pipeline has been designed with ancient DNA (aDNA) in mind, and includes several features especially useful for the analyses of ancient samples, but may be used for both modern and ancient samples.

The PALEOMIX pipeline has been published in Nature Protocols; if you make use of any part of the PALEOMIX pipeline and/or assosiated tools, then we ask that you kindly cite the following paper:
Schubert *et al*., "[Characterization of ancient and modern genomes by SNP detection and phylogenomic and metagenomic analysis using PALEOMIX](http://www.nature.com/nprot/journal/v9/n5/abs/nprot.2014.063.html)", Nature Protocols, May 2014, Volume 9 No 5 pp989-1101 (doi:10.1038/nprot.2014.063).

### Summary
The PALEOMIX pipeline consists of 3 major pipelines, hence forth referred to as the "BAM pipeline" (responsible for sequence processing and alignment), the "Phylogenetic pipeline" (responsible for genotyping and samples, multiple sequence alignment, and phylogenetic inference), and the "Metagenomic pipeline", responsible for carrying out metagenomic analyses on reads processed by the BAM pipeline: 

![Flow-chart of the PALEOMIX pipeline.](images/all_pipelines.png)

With the exception of the Metagenomic pipeline (as of now), this is accomplished through automated pipelines (this currently does not include the metagenomic analyses), which enables the processing of large amounts of data with minimal "hands-on" time. These are designed to automatically parallelize analytical steps where possible, and to run with minimal user-intervention. To guard against failed steps and to allow easy debugging of failures, all analyses are run in individual temporary folders, all output is logged (though only retained if the command fails), and results are only moved into the destination directory upon successful completion of the given task.

### The BAM Pipeline
The BAM pipeline takes de-multiplexed reads, and carries out the steps necessary to produce high-quality alignments against a reference sequence (in BAM format). This includes the trimming of adapter sequences, filtering of low quality reads, collapse of overlapping mate-pairs to reduce the error rate, mapping of reads using BWA or Bowtie2, filtering of PCR duplicates, analyses of / correction for *post-mortem* DNA damage, estimation of average coverages and depth-of-coverage histograms, and more. To ensure the correctness of the results, the pipeline invokes frequent validation of intermediate results (using Picard Tools ValidateSamFile.jar), and attempts to detect common errors in input files:

![Flow-chart of the BAM pipeline.](images/bam_pipeline.png)

To allow tailoring of the process to the needs of individual projects, many features may be disabled, and the behavior of most programs can be tweaked to suit the specific of a given project, down to and including only carrying out trimming, for projects where only the metagenomic analyses is of interest.


### The Phylogenetic Pipeline

The Phylogenetic Pipeline is designed to process alignments (BAM files) produced using the BAM Pipeline (described above), or produced using other means, and to carry out genotyping of regions of interest in that genome across one or more samples. Regions of interest may span anything from a few short genomic regions, to the complete exome of complex organisms (tens of thousands of genes), and entire genomes. 

Following genotyping, multiple sequence alignment may optionally be carried out (this is required if indels were called), and phylogenetic inference may be done one the complete set of regions, or a subset of regions, using a supermatrix approach using ExaML. 


### The Metagenomic Pipeline

The Metagenomic pipeline has not been implemented as an automated pipeline, but is described in [Schubert *et al*, 2014](http://www.nature.com/nprot/journal/v9/n5/abs/nprot.2014.063.html).

### Background
The PALEOMIX pipeline has been developed by researchers from Ludovic Orlando’s group at the Centre for GeoGenetics, University of Copenhagen, Denmark. It development was was supported by the Danish Council for Independent Research, Natural Sciences (FNU); the Danish National Research Foundation (DNRF94); a Marie-Curie Career Integration grant (FP7 CIG-293845); the Lundbeck foundation (R52-A5062).