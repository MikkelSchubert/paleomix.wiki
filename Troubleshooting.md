##### Table of Contents  
1. [Pipeline prerequisites](#1.)
   1. [Missing input files](#1.1.)
   2. [Missing executables](#1.2.)
   3. [Version of executables not compatible with pipeline](#1.3.) 
   4. [Java Runtime Environment outdated / UnsupportedClassVersionError](#1.4.)
2. [Failure during runtime](#2.)


<a name="1.">
## 1. Pipeline prerequisites
<a name="1.1.">
### 1.1. Missing input files

Before start, the BAM and Phylogenetic pipeline checks for the presence of all required files. Should one or more files be missing, and the missing file is NOT created by the pipeline itself, an error similar to the following will be raised, and the pipeline will not proceed:

    Required file does not exist, and is not created by a node:
        Filename: 000_prefix/rCRS.fasta
           Dependent node(s): [...]

This typically happens if the Makefile contains typos, or if the required files have been moved since the last time the makefile was executed. To proceed, it is necessary to determine the current location of the files in question, and update the makefile.


<a name="1.2.">
### 1.2. Missing executables / Version of executables not compatible with pipeline
Before starting to execute a makefile, the pipeline will check that the requisite programs are installed, and verify that the installed versions meet the minimum requirements. Should an executable be missing, an error similar to the following will be issued, and the pipeline will not run:

    Required executables are missing:
        bwa

Alternatively, the installed version of a program may be too old:

    Version requirement not met for 'Picard CreateSequenceDictionary.jar':
        Path:     /usr/bin/java
        Version:  v1.67
        Required: at least v1.82

If so, please refer to the documentation for the pipeline in question, and install/update the program to the version required by the pipeline. Note that the executable MUST be accessible by the PATH variable. If multiple versions of a program is installed, the version required by the pipeline must be first, which may be verified by using the "which" command:

    $ which -a bwa
    /home/username/bin/bwa
    /usr/local/bin/bwa


<a name="1.3.">
<a name="JRE_outdated">
### 1.3. Java Runtime Environment outdated / UnsupportedClassVersionError

If the version of the Java Runtime Environment (JRE) is too old, java programs may fail to run with the follow message: 

    Version could not be determined for 'GenomeAnalysisTK':
        Executable:     /usr/bin/java

    The version of the Java Runtime Environment on this
    system is too old; please check the the requirement
    for the program and upgrade your version of Java.

Or fail with a message similar to the following (abbreviated):

    Exception in thread "main" java.lang.UnsupportedClassVersionError: org/broadinstitute/sting/gatk/CommandLineGATK : Unsupported major.minor version 51.0
    at [...]

This problem is typically caused by the GenomeAnalysisTK (GATK), which as of version 2.6 requires Java 1.7 ([see here](http://www.broadinstitute.org/gatk/guide/article?id=2846)). To solve this problem, you will need to either upgrade your copy of Java, or disable the use of GATK in the pipeline.


## 2. Failure during runtime 

If a command fails while the pipeline is running (e.g. mapping, genotyping, validation of BAMs, etc.), the pipeline will print a message to the command-line and write a message to a log-file. The location of the log-file is specified using the --log-file command-line option. If --log-file is not specified, a time-stamped log-file is generated in the temporary folder specified using the --temp-root command-line option, and the location of this log-file is printed by the pipeline during execution:

    2014-01-07 09:46:19
    Pipeline; 1 failed, 202 done of 203 tasks:
      Log-file located at '/path/to/temp/bam_pipeline.20140107_094554_00.log'

Most error-messages will involve a message in the following form:

    <Validate BAM: 'ExampleProject.rCRS.realigned.bam'>: Error occurred running command:
        Error(s) running Node:
            Return-codes: [1]
            Temporary directory: '/path/to/temp/bam_pipeline/420032eb-070f-4462-be94-e018b2a9a58c'
	
            <Command = ['java', '-server', '-Xmx4g',
                        '-Djava.io.tmpdir=/path/to/temp/bam_pipeline/420032eb-070f-4462-be94-e018b2a9a58c',
                        '-Djava.awt.headless=true', '-XX:+UseSerialGC', '-jar',
                        '/Users/mischu/research/tools/opt/jar_root/ValidateSamFile.jar',
                        'I=ExampleProject.rCRS.realigned.bam', 'IGNORE=MATE_NOT_FOUND',
                        'IGNORE=INVALID_QUALITY_FORMAT']
            Status  = Exited with return-code 1
            STDOUT  = '/path/to/temp/bam_pipeline/420032eb-070f-4462-be94-e018b2a9a58c/rCRS.realigned.validated'
            STDERR* = '/path/to/temp/bam_pipeline/420032eb-070f-4462-be94-e018b2a9a58c/pipe_java_4454836272.stderr'
            CWD     = '/path/to/project'>

The task that failed was the validation of the BAM 'ExampleProject.rCRS.realigned.bam' using Picard ValidateSamFile, which terminated with return-code 1. For each command involved in a given task ('node'), the command-line (as the list passed to '[Popen](http://docs.python.org/2.7/library/subprocess.html)'), return code, and current working directory (CWD) is shown. 

In addition, STDOUT and STDERR always either piped to files, or to a different command. In the example given, STDOUT is piped to the file 'rCRS.realigned.validated', while STDERR is piped to the file 'pipe_java_4454836272.stderr'. The asterisks in 'STDERR*' indicates that this filename was generated by the pipeline itself, in order to ensure that the output was saved for later debugging.

To determine the cause of the failure (indicated by the non-zero return-code), examine the output of each command involved in the node. Normally, messages relating to failures may be found in the STDERR file, but in some cases (in this case) the cause is found in the STDOUT file:

    ERROR: Record 87, Read name Seq_1029_157_127_rv_0\2, Both mates are marked as second of pair
    ERROR: Record 110, Read name Seq_1029_157_127_rv_0\1, Both mates are marked as first of pair
    ...

This particular error indicates that the same reads have been included multiple times in the makefile (see the [[BAM pipeline specific troubleshooting]]) section. If the error is not described in either this section, or the [[Phylogeny pipeline specific troubleshooting]] section, then please refer to the documentation for the program that failed, and/or contact us for support.