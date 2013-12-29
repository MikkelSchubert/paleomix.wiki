The following programs are required for various parts of the
pipeline. The version numbers given below specify the minimum version
required to run the pipeline.

**Genotyping:**

 * [BEDTools](https://code.google.com/p/bedtools/) v2.16.0+
   ([Quinlan and Hall 2010](http://www.ncbi.nlm.nih.gov/pubmed/20110278))
 * [SAMTools](http://samtools.sourceforge.net) v0.1.18+
   ([Li et al 2009](http://www.ncbi.nlm.nih.gov/pubmed/19505943))
 * [Tabix](http://samtools.sourceforge.net/) v0.2.5

Both the 'tabix' and the 'bgzip' executable from the Tabix package
must be installed.

**Multiple Sequence Alignment:**

* [MAFFT v7+](http://mafft.cbrc.jp/alignment/software/)
  ([Katoh and Standley 2013](http://www.ncbi.nlm.nih.gov/pubmed/23329690))

Note that the pipeline requires that the algorithm-specific MAFFT
commands (e.g. 'mafft-ginsi', 'mafft-fftnsi'). These are automatically
created by the 'make install' command.

**Phylogenetic Inference:**

* [RAxML v7.3.2+](https://github.com/stamatak/standard-RAxML)
  ([Stamatakis 2006](http://www.ncbi.nlm.nih.gov/pubmed/16928733))
* [ExaML v1.0.5+, parser v1.0.2+](https://github.com/stamatak/ExaML)

The pipeline expects a single-threaded binary named 'raxmlHPC' for
RAxML. The pipeline expects the ExaML binary to be named 'examl', and
the parser binary to be named 'examlParser'. Compiling and running
ExaML requires an MPI implementation (e.g. Open-MPI;
http://www.open-mpi.org/), even if ExaML is run single-threaded.

Both programs offer a variety of makefiles suited for different
server-architectures and use-cases. If in doubt, use the
Makefile.SSE3.gcc makefiles, which are compatible with most modern
systems:

    $ make -f Makefile.SSE3.gcc


### Testing the pipeline
An example project is included with the phylogenetic pipeline, and it is recommended to run this project in order to verify that the pipeline and required applications have been correctly installed. Note that running this example project requires that the BAM pipeline has already been installed (see [[here|Installing the bam pipeline]]):

    $ cd ~/install/pypeline/examples/phylo_pipeline/alignment/
    $ ./setup.sh
    $ bam_pipeline run 000_makefile.yaml
    $ cd ../phylogeny
    $ phylo_pipeline genotype+msa+phylogeny 000_makefile.yaml