# Stage input files and create workunits (WUs)

0. Input files must be prepared to be packaged into WUs.
   * In this example, we used a file of [whole genome sequecing data](ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/NA12878/NIST_NA12878_HG001_HiSeq_300x/131219_D00360_005_BH814YADXX/Project_RM8398/Sample_U0a/U0a_CGATGT_L001_R1_001.fastq.gz)
   * The file was split into smaller chunks using this [Python script](https://github.com/biopython/biopython.github.io/blob/master/wiki/Split_large_file.md).