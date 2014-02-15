## 1. Makefiles
### 1.1. Input files included multiple times in makefile
### 1.2. Target name used multiple times

## 2. General errors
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
		

## 3. AdapterRemoval
The AdapterRemoval task will attempt to determine verify the quality-offset specified in the makefile; if the contents of the file does not match the expected offset (i.e. contains quality scores that fall outside [the range expected with that offset](http://en.wikipedia.org/wiki/FASTQ_format#Encoding)), the task will be aborted.

### 3.1. Incorrect quality offsets specified in makefile
In case where the sequence data can be determined to contain FASTQ records with a different quality offset than that specified in the makefile, the task will be aborted with the message corresponding to the following:

    <AdapterRM (SE): '000_data/TGCTCA_L1_R1_02.fastq.gz' -> 'ExampleProject/reads/Synthetic_Sample_1/TGCTCA/Lane_1_002/reads.*'>: Error occurred running command:
        Error(s) running Node:
            Temporary directory: '/tmp/bam_pipeline/50513d33-7117-4092-9d2b-04532b7c8e30'

        FASTQ file contains quality scores with wrong quality score offset (33); expected reads with quality score offset 64. Ensure that the 'QualityOffset' specified in the makefile corresponds to the input.
            Filename = 000_data/TGCTCA_L1_R1_02.fastq.gz

Please verify the format of the input file, and update the makefile to use the correct QualityOffset before starting the pipeline. 


### 3.2. Input file contains mixed FASTQ quality scores
In case where the sequence data can be determined to contain FASTQ records with a different quality scores corresponding to the both of the possible offsets (for example both "!" and "a"), the task will be aborted with the message corresponding to the following example:
 
    <AdapterRM (SE): '000_data/TGCTCA_L1_R1_02.fastq.gz' -> 'ExampleProject/reads/Synthetic_Sample_1/TGCTCA/Lane_1_002/reads.*'>: Error occurred running command:
        Error(s) running Node:
            Temporary directory: '/tmp/bam_pipeline/13d39f62-795b-47c7-a858-d78d9ce17da2'
	
        FASTQ file contains quality scores with both quality offsets (33 and 64); file may be unexpected format or corrupt. Please ensure that this file contains valid FASTQ reads from a single source.
        Filename = '000_data/TGCTCA_L1_R1_02.fastq.gz'

This error would suggest that the input-file contains a mix of FASTQ records from multiple sources, e.g. resulting from the concatenation of multiple sets of data. If so, make use of the original data, and ensure that the quality score offset set for each is set correctly.

### 3.3. Input file does not contain quality scores
If the input files does not contain any quality scores (e.g. due to malformed FASTQ records), the task will terminate, as these are required by the AdapterRemoval program. Please ensure that the input files are valid FASTQ files before proceeding.

### 3.4. Input files in FASTA format / not in FASTQ format
If the input file can be determined to be in FASTA format, or otherwise be determined to not be in FASTQ format, the task will terminate with the following message:

<AdapterRM (SE): '000_data/TGCTCA_L1_R1_02.fastq.gz' -> 'ExampleProject/reads/Synthetic_Sample_1/TGCTCA/Lane_1_002/reads.*'>: Error occurred running command:
    Error(s) running Node:
        Temporary directory: '/tmp/mischu/bam_pipeline/2343e840-0442-4048-ab94-849eabb4a767'
	
        Input file appears to be in FASTA format (header starts with '>', expected '@'), but only FASTQ files are supported
        Filename = '000_data/TGCTCA_L1_R1_02.fastq.gz'

Note that the pipeline only supports FASTQ files as input for the trimming stage, and that these have to be either uncompressed, gzipped, or bzipped. Other compression schemes are not supported at this point in time.

## 4. BWA
### 4.1. [gzclose] buffer error
### 


## 5. Validate BAM
### 5.1. Both mates are marked as second / first of pair