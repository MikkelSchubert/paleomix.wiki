##### Table of Contents  

1. [Makefiles](#1.)
   1. [Input files included multiple times in makefile](#1.1.)
   2. [Target name used multiple times](#1.2.)
2. [General errors](#2.)
   1. [OutOfMemoryException (PicardTools, GATK, etc.)](#2.1.)
3. [AdapterRemoval](#3.)
   1. [Incorrect quality offsets specified in makefile](#3.1.)
   2. [Input file contains mixed FASTQ quality scores](#3.2.)
   3. [Input file does not contain quality scores](#3.3.)
   4. [Input files in FASTA format / not in FASTQ format](#3.4.)
4. [BWA](#4.)
   1. [BWA prefix generated using different version of BWA / corrupt index](#4.1.):
      1. [bwt_restore_sa] SA-BWT inconsistency: seq_len is not the same
      2. [bns_restore_core] fail to open file './rCRS.fasta.nt.ann'
      3. Segmentation faults
   2. [[gzclose] buffer error](#4.2.)
5. [Validate BAM](#5.)
   1. [Both mates are marked as second / first of pair](#5.1.)


<a name="1.">
## 1. Makefiles
<a name="1.1.">
### 1.1. Input files included multiple times in makefile
<a name="1.2.">
### 1.2. Target name used multiple times

<a name="2.">
## 2. General errors
<a name="2.1.">
### 2.1. OutOfMemoryException (PicardTools, GATK, etc.)

By default, the BAM pipeline will limit the amount of heap-space used by Java programs to 4GB, which may prove insufficient in some instances. This will result in the failing program terminating with a stacktrace, such as the following:

    Exception in thread "main" java.lang.OutOfMemoryError
    at net.sf.samtools.util.SortingLongCollection.<init>(SortingLongCollection.java:101)
    at net.sf.picard.sam.MarkDuplicates.generateDuplicateIndexes(MarkDuplicates.java:443)
    at net.sf.picard.sam.MarkDuplicates.doWork(MarkDuplicates.java:115)
    at net.sf.picard.cmdline.CommandLineProgram.instanceMain(CommandLineProgram.java:158)
    at net.sf.picard.sam.MarkDuplicates.main(MarkDuplicates.java:97)

To resolve this issue, increase the maximum amount of heap-space used using the "--jre-option" command-line option; this command-line options permits the passing of options to the Java Runtime Environment (JRE). For example, to increase the maximum to 4gb, run the BAM pipeline as follows 			
					
    $ bam_pipeline run [...] --jre-option -Xmx8g
		

<a name="3.">
## 3. AdapterRemoval
The AdapterRemoval task will attempt to determine verify the quality-offset specified in the makefile; if the contents of the file does not match the expected offset (i.e. contains quality scores that fall outside [the range expected with that offset](http://en.wikipedia.org/wiki/FASTQ_format#Encoding)), the task will be aborted.

<a name="3.1.">
### 3.1. Incorrect quality offsets specified in makefile
In case where the sequence data can be determined to contain FASTQ records with a different quality offset than that specified in the makefile, the task will be aborted with the message corresponding to the following:

    <AdapterRM (SE): '000_data/TGCTCA_L1_R1_02.fastq.gz' -> 'ExampleProject/reads/Synthetic_Sample_1/TGCTCA/Lane_1_002/reads.*'>: Error occurred running command:
        Error(s) running Node:
            Temporary directory: '/tmp/bam_pipeline/50513d33-7117-4092-9d2b-04532b7c8e30'

        FASTQ file contains quality scores with wrong quality score offset (33); expected reads with quality score offset 64. Ensure that the 'QualityOffset' specified in the makefile corresponds to the input.
            Filename = 000_data/TGCTCA_L1_R1_02.fastq.gz

Please verify the format of the input file, and update the makefile to use the correct QualityOffset before starting the pipeline. 


<a name="3.2.">
### 3.2. Input file contains mixed FASTQ quality scores
In case where the sequence data can be determined to contain FASTQ records with a different quality scores corresponding to the both of the possible offsets (for example both "!" and "a"), the task will be aborted with the message corresponding to the following example:
 
    <AdapterRM (SE): '000_data/TGCTCA_L1_R1_02.fastq.gz' -> 'ExampleProject/reads/Synthetic_Sample_1/TGCTCA/Lane_1_002/reads.*'>: Error occurred running command:
        Error(s) running Node:
            Temporary directory: '/tmp/bam_pipeline/13d39f62-795b-47c7-a858-d78d9ce17da2'
	
        FASTQ file contains quality scores with both quality offsets (33 and 64); file may be unexpected format or corrupt. Please ensure that this file contains valid FASTQ reads from a single source.
        Filename = '000_data/TGCTCA_L1_R1_02.fastq.gz'

This error would suggest that the input-file contains a mix of FASTQ records from multiple sources, e.g. resulting from the concatenation of multiple sets of data. If so, make use of the original data, and ensure that the quality score offset set for each is set correctly.

<a name="3.3.">
### 3.3. Input file does not contain quality scores
If the input files does not contain any quality scores (e.g. due to malformed FASTQ records), the task will terminate, as these are required by the AdapterRemoval program. Please ensure that the input files are valid FASTQ files before proceeding.

<a name="3.4.">
### 3.4. Input files in FASTA format / not in FASTQ format
If the input file can be determined to be in FASTA format, or otherwise be determined to not be in FASTQ format, the task will terminate with the following message:

<AdapterRM (SE): '000_data/TGCTCA_L1_R1_02.fastq.gz' -> 'ExampleProject/reads/Synthetic_Sample_1/TGCTCA/Lane_1_002/reads.*'>: Error occurred running command:
    Error(s) running Node:
        Temporary directory: '/tmp/bam_pipeline/2343e840-0442-4048-ab94-849eabb4a767'
	
        Input file appears to be in FASTA format (header starts with '>', expected '@'), but only FASTQ files are supported
        Filename = '000_data/TGCTCA_L1_R1_02.fastq.gz'

Note that the pipeline only supports FASTQ files as input for the trimming stage, and that these have to be either uncompressed, gzipped, or bzipped. Other compression schemes are not supported at this point in time.

<a name="4.">
## 4. BWA
<a name="4.1.">
### 4.1. BWA prefix generated using different version of BWA / corrupt index
Between versions 0.5 and 0.6, BWA changed the binary format used to store the index sequenced produced using the command "bwa index". Version 0.7 is compatible with indexes generated using v0.6. The pipeline will attempt to detect the case where the current version of BWA does not correspond to the version used to generate the index, and will terminate if that is the case.

As the two formats contain both contain files with the same names, the two formats cannot co-exist in the same location. Thus to resolve this issue, either create a new index in a new location, and update the makefile to use that location, or delete the old index files (path/to/prefix.fasta.*), and re-index it by using the command "bwa index path/to/prefix.fasta", or by simply re-starting the pipeline.

However, because the filenames used by v0.6+ is a subset of the filenames used by v0.5.x, it is possible to accidentally end up with a prefix that appears to be v0.5.x to the pipeline, but in fact contains a mix of v0.5.x and v0.6+ files. This situation, as well as corruption of the index, may result in the following errors:

1. [bwt_restore_sa] SA-BWT inconsistency: seq_len is not the same
2. [bns_restore_core] fail to open file './rCRS.fasta.nt.ann'
3. Segmentation faults when running 'bwa aln'; these are reported as "SIGSEGV" in the file pipe.errors

If this occurs, removing the old prefix files and generating a new index is advised (see above).

<a name="4.2.">
### 4.2. [gzclose] buffer error
On some systems, BWA may terminate with an "[gzclose] buffer error" error when mapping empty files (sometimes produced by AdapterRemoval). This is caused by a bug / regression in some versions of [zlib](http://www.zlib.net/), included with some distributions. As it is typically not possible to upgrade zlib without a full system update, BWA may instead be compiled using a up-to-date version of zlib, as shown here for zlib v1.2.8 and BWA v0.5.10:

    $ wget http://downloads.sourceforge.net/project/bio-bwa/bwa-0.5.10.tar.bz2
    $ tar xvjf bwa-0.5.10.tar.bz2
    $ cd bwa-0.5.10
    $ sed -e's#INCLUDES=#INCLUDES=-Izlib-1.2.8/ #' -e's#-lz#zlib-1.2.8/libz.a#' Makefile > Makefile.zlib
    $ wget http://zlib.net/zlib-1.2.8.tar.gz
    $ tar xvzf zlib-1.2.8.tar.gz
    $ cd zlib-1.2.8
    $ ./configure
    $ make
    $ cd ..
    $ make -f Makefile.zlib

The resulting "bwa" executable must be placed in the PATH *before* the version of BWA built against the outdated version of zlib.

<a name="5.">
## 5. Validate BAM
<a name="5.1.">
### 5.1. Both mates are marked as second / first of pair
This error message may occur during validation of the final (realigned) BAM, if the input files specified for different libraries contained duplicates reads (*not* PCR duplicate). In that case, the final BAM will contain multiple copies of the same data, thereby risking a significant bias in downstream analyses. 

The following demonstrates this problem, using a contrieved example based on the examples/bam_example project included with the pipeline:

    $ bam_pipeline run 000_makefile.yaml
    ...
    <Validate BAM: 'ExampleProject.rCRS.realigned.bam'>: Error occurred running command:
        Error(s) running Node:
            Temporary directory: '/tmp/bam_pipeline/9a5beba9-1b24-4494-836e-62a85eb74bf3'

        Error(s) running Node:
            Return-codes: [1]
            Temporary directory: '/tmp/bam_pipeline/9a5beba9-1b24-4494-836e-62a85eb74bf3'

        <Command = ['java', '-server', '-Xmx4g',
                   '-Djava.io.tmpdir=/tmp/bam_pipeline/9a5beba9-1b24-4494-836e-62a85eb74bf3',
                   '-Djava.awt.headless=true', '-XX:+UseSerialGC', '-jar',
                   '/home/research/tools/opt/jar_root/ValidateSamFile.jar',
                   'I=ExampleProject.rCRS.realigned.bam', 'IGNORE=MATE_NOT_FOUND',
                   'IGNORE=INVALID_QUALITY_FORMAT']
         Status  = Exited with return-code 1
         STDOUT  = '/tmp/bam_pipeline/9a5beba9-1b24-4494-836e-62a85eb74bf3/rCRS.realigned.validated'
         STDERR* = '/tmp/bam_pipeline/9a5beba9-1b24-4494-836e-62a85eb74bf3/pipe_java_20885232.stderr'
         CWD     = '/home/temp/bam_example'>

Picard's ValidateSamfile prints the error messages to STDOUT, the location of which is indicated above:

    $ cat '/tmp/bam_pipeline/9a5beba9-1b24-4494-836e-62a85eb74bf3/rCRS.realigned.validated'
    ERROR: Record 684, Read name Seq_101_1324_104_rv_0\2, Both mates are marked as second of pair
    ERROR: Record 6810, Read name Seq_1171_13884_131_fw_0\2, Both mates are marked as second of pair

To identify the source of the problems, the problematic reads may be extracted from the BAM file:

    $ samtools view ExampleProject.rCRS.realigned.bam|grep -w "^Seq_101_1324_104_rv_0"
    Seq_101_1324_104_rv_0\2	131	NC_012920_1	1325	60	100M	=	1325	-1	TAGGTCAAGGTGTAGTCCATGAGGTGGCAAGAAATGGGCTACATTTTCTACCCCAGAAAACTACGATAGCCCTTATGAAACTTAAGGGTCGAAGGTGGAT	IIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIII	X0:i:1	X1:i:0	MD:Z:15C84	PG:Z:MarkDuplicates.5	RG:Z:ACGATA	XG:i:0	AM:i:37	NM:i:1	SM:i:37	XM:i:1	XO:i:0	MQ:i:60	XT:A:U
    Seq_101_1324_104_rv_0\2	131	NC_012920_1	1325	60	100M	=	1325	1	TAGGTCAAGGTGTAGTCCATGAGGTGGCAAGAAATGGGCTACATTTTCTACCCCAGAAAACTACGATAGCCCTTATGAAACTTAAGGGTCGAAGGTGGAT	****************************************************************************************************	X0:i:1	X1:i:0	MD:Z:15C84	PG:Z:MarkDuplicates	RG:Z:TGCTCA	XG:i:0	AM:i:37	NM:i:1	SM:i:37	XM:i:1	XO:i:0	MQ:i:60	XT:A:U
    Seq_101_1324_104_rv_0\1	16	NC_012920_1	1327	37	51M2D49M	*	0	0	GGTCAAGGTGTAGTCCATGAGGTGGCAAGAGATGGGCTACATTTTCTACCCGAAAACTACGATAGCCCTTATGAAACTTAAGGGTCGAAGGTGGATTTAG	****************************************************************************************************	X0:i:1	X1:i:0	MD:Z:13C16A20^CA49	PG:Z:MarkDuplicates	RG:Z:TGCTCA.1	XG:i:2	NM:i:4	XM:i:2	XO:i:1	XT:A:U
    Seq_101_1324_104_rv_0\1	89	NC_012920_1	1327	60	51M2D49M	*	0	0	GGTCAAGGTGTAGTCCATGAGGTGGCAAGAGATGGGCTACATTTTCTACCCGAAAACTACGATAGCCCTTATGAAACTTAAGGGTCGAAGGTGGATTTAG	IIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIII	X0:i:1	X1:i:0	MD:Z:13C16A20^CA49	PG:Z:MarkDuplicates.5	RG:Z:ACGATA	XG:i:2	AM:i:37	NM:i:4	SM:i:37	XM:i:2	XO:i:1	XT:A:U

Note that both mate pairs are duplicated. The source of the reads may be determined using the "RG" tags (here "ACGATA" and "TGCTCA.1"), which for the pipeline corresponds to the library names. Once these are known, the corresponding FASTQ files may be examined to determine the source of the duplicate reads.

Note that it is currently not possible to detect this problem for single-ended reads. Nor is it possible to detect if the duplicates are located within the same library, as these gets filtered by the duplicate removal step. The addition of an earlier, more comprehensive check for this problem is planned.