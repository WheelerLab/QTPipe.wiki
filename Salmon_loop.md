## About

## Important Options

## All options 

```
      -a | --annotation) 
          annotation file corresponding to the genome
      -b | --bamdirectory) 
	  directory containing the bam files to be processed
      -f | --fastqdirectory) 
	  directory containing the fastq files to be processed
      -l | --librarytype) 
	  what type of reads are being aligned. Uses A by default to automatically attempt to infer what type of reads are being used. Please look at the Salmon documentation for further explanation of this option.
      -m | --meanthreshold) 
	  Filtering threshold used by the salmon parser script. Defines the minimum mean TPM for a given transcript for it to remain in the final combined quantification file.
      -o | --outputdirectory) 
	  directory where you'd like to send all your quantification files
      -s | --samplelist) 
	  full path to the list of samples you would like to process. See above for formatting of sample list.
      -t | --transcript)
	  full path to the reference transcript file.
      -v | --variancethreshold) 
	  Filtering threshold used by the salmon parser script. Defines the minimum variance of TPM for a given transcript for it to remain in the final combined quantification file.
```

## Defaults
```
LibraryTypeDefault=A
MeanThresholdDefault=0.1
OutputDirectoryDefault=~/SalQuant
VarianceThresholdDefault=0.1
```