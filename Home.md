#  Instructions for processing demultiplexed Illumina fastq (in this case its NextSeq reads): Quality Filtering using [illumina utils](https://github.com/merenlab/illumina-utils).

### Hello microbial ecologist.  You should have some familiarity with a unix terminal before you begin here.  If you have none, I'm sure you can do this!  Just navigate to Applications > Utilities > Terminal. Open it up and begin.  

1.collect all of your demultiplexed reads into a single directory.  There should be a "R1" and "R2" file for each sample which specifies read1 and read2 of a paired end sequencing run.  Something like this. You will notice that we are processing 11 samples here.

    5St14-JHV3_S11_R1_001.fastq.gz    S1MPOST-ABM7_S6_R1_001.fastq.gz
    5St14-JHV3_S11_R2_001.fastq.gz    S1MPOST-ABM7_S6_R2_001.fastq.gz
    9St14-JHV1_S10_R1_001.fastq.gz    S1SPOST-ABM6_S3_R1_001.fastq.gz
    9St14-JHV1_S10_R2_001.fastq.gz    S1SPOST-ABM6_S3_R2_001.fastq.gz
    N1DPOST-ABM3_S8_R1_001.fastq.gz   S2DPOST-ABM9_S9_R1_001.fastq.gz
    N1DPOST-ABM3_S8_R2_001.fastq.gz   S2DPOST-ABM9_S9_R2_001.fastq.gz
    N1MPOST-ABM2_S2_R1_001.fastq.gz   S2SPOST-ABM4_S1_R1_001.fastq.gz
    N1MPOST-ABM2_S2_R2_001.fastq.gz   S2SPOST-ABM4_S1_R2_001.fastq.gz
    N1SPOST-ABM1_S7_R1_001.fastq.gz   S3MPOST-ABM23_S5_R1_001.fastq.gz
    N1SPOST-ABM1_S7_R2_001.fastq.gz   S3MPOST-ABM23_S5_R2_001.fastq.gz
    N3MPOST-ABM20_S4_R1_001.fastq.gz  
    N3MPOST-ABM20_S4_R2_001.fastq.gz

2.Create a "samples.txt" file that you can use to identify each of your samples in a forloop for processing using this simple unix command.   
 
