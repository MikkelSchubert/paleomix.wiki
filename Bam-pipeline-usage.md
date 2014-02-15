The 'bam\_pipeline mkfile' command can be used to create a makefile
template in [YAML](http://www.yaml.org) format. In addition to the
various options for the programs run during the pipeline (documented
in the template), it is necessary to specify the name and location of
target sequences (termed Prefixes) and each sample to be processed
(grouped under one or more targets).

    $ bam_pipeline mkfile > makefile.yaml

If 'SampleSheet.csv' files are present, these may be specified as
arguments to 'bam_pipeline mkfile', at which point the information
found in the file is incorporated into the makefile template. The
quality of the resulting makefile will depend heavily on the quality
of the information in the 'SampleSheet.csv' files, so it is
recommended that the output be inspected carefully:

    $ bam_pipeline mkfile reads/SampleSheet.csv > makefile.yaml

An example project, based on synthetic reads generated from the rCRS,
is included in the distribution under examples/bam_pipeline. The
pipeline is executed using the 'run' command:

    $ bam_pipeline run [OPTIONS] <MAKEFILE>


### Prefixes
Prefixes are built using either the BWA command "bwa index" or the
Bowtie2 command "bowtie2-build". The pipeline expects the prefixes to
correspond to the input filename, as would be the case if (for
example) "bwa index" was run as follows:

    $ bwa index prefixes/genome.fa

The pipeline will automatically carry out indexing of the FASTA files,
and therefore requires write-access to the folder containing the FASTA
files. If this is not possible, one may simply create a folder
containing symbolic links to the original FASTA files.

Specifying which FASTA file to align sequences is accomplished as
follows:

    Prefixes:
      my_genome:
        Path: prefixes/genome.fa

The name of the prefix (here 'my_genome') will be used to name the
resulting files and in resulting tables that are generated. Typical
names include 'hg19', 'EquCab20', and other standard abbrivations for
reference genomes, accession numbers, and the like. Multiple prefixes
can be specified, but each name MUST be unique:

    Prefixes:
      my_genome:
        Path: prefixes/genome.fa
      another_genome:
        Path: prefixes/genome2.fa


Additional options for the prefixes are documented below.

**WARNING:** If alignments are to be carried out against the human
nuclear genome, chromosomes MUST be ordered by their number for GATK
to work!  See the GATK
[FAQ](http://www.broadinstitute.org/gatk/guide/topic?name=faqs#id1204)
for more information.


### Target information
Each makefile must contain one or more targets, which are described by
4 properties, and a path:

 1. A unique target name, used as a prefix for the resulting output
    files.
 2. One or more samples for a target, used to set the SM readgroup tag
    in BAM files. For simple projects with only one sample, this can
    simply be the same name as the target.
 3. One or more libraries for a sample, used to set the LB readgroup
    tag in BAM files. It is recommended to use a name that allows for
    the subsequent identification of the physical library used to
    generate these reads, for exampel the index used during multiple
    plexing. Note that duplicates are removed per library!
 4. One or more lanes for a library, used to set the PU readgroup tag
    in BAM files.

In addition to this information, a path to the FASTQ files are
required. This path may contain wild-cards, if multiple files were
generated for a given lane.

For example, assuming that we have a sample which we have given the
barcode 'ED209', from which we have run one lane (#2) of the library
using the index 'ACGTTA', which we located in
'reads/ED209_ACGTTA_L002_R1_*.fastq.gz' we might use the following
structure:

    ED209:
      ED209:
        ACGTTA:
          Lane01: 'reads/ED209_ACGTTA_L002_R1_*.fastq.gz'

Paired-ended data is expected to be split into two sets of files, one
for each mate, and are specified by adding the '{Pair}' value to the
path, which is replaced by '1' and by '2' during setup. For example,
mates are typically specified using 'R1' and 'R2' for Illumina data,
so the example above for PE data would become:

    ED209:
      ED209:
        ACGTTA:
          Lane01: 'reads/ED209_ACGTTA_L002_R{Pair}_*.fastq.gz'

As noted above, any number of targets, samples, libraries and lanes
may be specified:

    Target_1:
      Sample_1:
        Library_1:
          Lane_1: ...
          Lane_2: ...
        Library_2: ...
      Sample_2: ...
    Target_2: ...

### Additional options for prefixes
Each prefix may be assigned a label (see the template for a list of
possible values), which is useful if these two are aligned separately.
If both the 'mitochondrial' and the 'nuclear' labels are specified, the
summary file that is generated will contain information aggregating the
information for each of these prefixes under the name
'endogenous'. Each label may be specified any number of times. For
example:

    Prefixes:
      hg19:
        Path: prefixes/hg19.fa
        Label: nuclear
      chrM:
        Path: prefixes/rCRS.fa
        Label: mitochondrial

In addition, it is possible to specify multiple prefixes at once using
wildcards. To enable this option, postfix the name of the prefix with
a wildcard ('*') and add wildcards to the Path. This is helpful if
sequences are to be aligned against many genomes. For example, if the
folder 'indices' contains 'hg19.fa' and 'rCRS.fa', the following
settings would be equivalent to the above, except that no Labels are
set:

    Prefixes:
      human*:
        Path: prefixes/*.fa

If a Label is specified, it is applied to all prefixes that are found.

Finally, areas of interest may be specified for which coverage and
depth information is to be calculated. Each area has a name (used in
the output files), and points to a bedfile containing the relevant
regions of the genome. If no names are given in the BED file, the
intervals are merged by contig, and named after the contig with a
wildcard ("*") appended. The following example demonstrates how this
may be accomplished, using a BED file located at
'prefixes/hg19.exome.bed':

    Prefixes:
      hg19:
        Path: prefixes/hg19.fa
        AreasOfInterest:
          Exome: prefixes/hg19.exome.bed

### Alternative input files
By default, all files specified for
lanes are trimmed using AdapterRemoval. If reads have already been
trimmed, these can be specified as follows, using the same read-types
as in the 'ExcludeReads' options. For example:

    ED209:
      ED209:
        ACGTTA:
          Lane01: 
            Single: reads/trimmed.fa.gz # Path to SE reads
            Paired: reads/trimmed.{Pair}.fa.gz # Path to PE reads (must have {Pair} component)

If reads have already been mapped, the BAM can be incorporated into
the project, in which case the BAM is retagged using the specified
properties, and merged into the final BAM file. This is done by
specifying the name of the prefix instead of a read-type. These are
assumed to contain SE and/or PE reads, and not collapsed reads. For
example, assuming that we are using the prefix 'hg19':

    ED209:
      ED209:
        ACGTTA:
          Lane01:
            hg19: bams/old.bam