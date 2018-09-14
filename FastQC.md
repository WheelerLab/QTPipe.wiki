## How to run FastQC

Unlike the rest of this script FastQC does not require a wrapper script as it can be run easily on a large number of samples. FastQC treats every file fed to it as an indpendent sample, whether paired end or not, allowing for independent validation of sequence quality for reads. To run FastQC on a large quantity of files one can simply feed it a list of files to run on or use wildcards as follows:

```
fastqc r1.fastq.gz r2.fastq.gz r3.fastq.gz #etc
#or with wildcards
fastqc *.fastq.gz
```
from there you only need to unzip the folders and extract what you're looking for
```
unzip *fastqc.zip
#see unzip manual page for more options
```