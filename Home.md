The RNA sequence analysis pipeline is meant to perform analysis on high volumes of RNA-seq data. It performs a full suite of analysis for users and automates the usage of multiple software for ease of use. The pipeline is capable of performing the following analyses with the listed software:

* Raw sequence quality analysis with FASTQC
* Sequence Alignment with STAR
* Splicing quantification with Leafcutter
* Transcript gene quantification with Salmon
* eQTL identification with MatrixEQTL

Currently only eQTL analysis has been found to be possible. Strategies for sQTL analysis are being tested including the inclusion of WASP for filtering of allelic biases.
