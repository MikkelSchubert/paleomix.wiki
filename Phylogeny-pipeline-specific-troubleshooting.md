##### Table of Contents  

1. [Makefiles](#1.)
2. [General errors](#2.)
3. [Genotyping](#3.)
4. [Multiple Sequence Alignment](#4.)
5. [Phylogenetic Inference](#5.)
   1. [ExaMLParser fails with segmentation fault (SIGSEV)](#5.1.)


<a name="1.">
## 1. Makefiles


<a name="2.">
## 2. General errors


<a name="3.">
## 3. Genotyping


<a name="4.">
## 4. Multiple Sequence Alignment


<a name="5.">
## 5. Phylogenetic Inference
<a name="5.1.">
### 5.1. ExaMLParser fails with segmentation fault (SIGSEV)
For at least one version of GCC (4.8.1-10ubuntu9), the ExaML parser will fail with a segmentation fault. This appears to be caused by a miscompilation. This problem may be avoided by compiling the ExaML parser with "-O1" instead of "-O2":

Assuming that ExaML has been cloned into ~/install/ExaML, this may be done as follows:

    $ cd ~/install/ExaML/parser
    $ sed -e's#-O2#-O1#' Makefile.SSE3.gcc > Makefile.SSE3.gcc.fixed
    $ make -f Makefile.SSE3.gcc.fixed clean all

The resulting "parser" executable next must be renamed to "examlParser" and placed in the PATH.