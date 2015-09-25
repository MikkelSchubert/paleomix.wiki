The BAM pipeline requires the following programs:

 * [AdapterRemoval](https://github.com/MikkelSchubert/adapterremoval/) v1.5+ (v2+ recommended)
   ([Lindgreen 2013](http://www.ncbi.nlm.nih.gov/pubmed/22748135))
 * [BEDTools](https://code.google.com/p/bedtools/) v2.16.0+
   ([Quinlan and Hall 2010](http://www.ncbi.nlm.nih.gov/pubmed/20110278))
 * [Bowtie2](http://bowtie-bio.sourceforge.net/bowtie2/) 2.1.0+
   ([Langmead and Salzberg 2012](http://www.ncbi.nlm.nih.gov/pubmed/22388286))
 * [BWA](http://bio-bwa.sourceforge.net/) v0.5.9+, or 0.6.2+, or v0.7.5+
   ([Li and Durbin 2009](http://www.ncbi.nlm.nih.gov/pubmed/19451168))
 * [SAMTools](http://samtools.sourceforge.net) v0.1.18+
   ([Li et al 2009](http://www.ncbi.nlm.nih.gov/pubmed/19505943))

Either BWA and Bowtie2 needs to be installed, corresponding to the
program that the user enables in the makefiles (see below).

  * [mapDamage](http://ginolhac.github.io/mapDamage/) v2.0.2+
    ([Hákon et al 2013](http://www.ncbi.nlm.nih.gov/pubmed/23613487))

Note that the GNU Scientific Library (GSL) and the R packages listed
in the mapDamage instructions are required for rescaling support;
inline, gam, Rcpp, RcppGSL and ggplot2 (>=0.9.2). Use the following
commands to verify that GSL / R packages have been correctly
installed:

    $ mapDamage --check-R-packages
    $ gsl-config

In addition, the JARs for the following programs are required:
 * [Picard tools](http://picard.sourceforge.net/) v1.82+
 * [GATK](http://www.broadinstitute.org/gatk/) (any version)
   ([McKenna et al 2010](http://www.ncbi.nlm.nih.gov/pubmed/20644199))


The Picard Tools JARs (.jar) files are expected to be located in ~/install/jar_root/ by default, but this behaviour may be changed using either the --jar-root command-line option, or the global configuration file (see [[here|Setting default options]]). The GATK JAR is only required if the user wishes to carry out local realignment near indels (recommended), and is expected to be placed in the same folder as the Picard Tools JARs.


### Testing the pipeline
An example project is included with the BAM pipeline, and it is recommended to run this project in order to verify that the pipeline and required applications have been correctly installed:

    $ cd ~/install/pypeline/examples/bam_pipeline/
    $ bam_pipeline run 000_makefile.yaml

In case of errors, please consult the [[troubleshooting|Troubleshooting]] sections
