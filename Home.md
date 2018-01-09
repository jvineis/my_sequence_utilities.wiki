#  Instructions for processing paired demultiplexed Illumina fastq (in this case its NextSeq reads): Quality Filtering and merging using [illumina utils](https://github.com/merenlab/illumina-utils).

### Hello microbial ecologist.  You should have some familiarity with a unix terminal before you begin here.  If you have none, I'm sure you can do this!  Just navigate to Applications > Utilities > Terminal. Open it up and begin.  You will also need to have installed the illumina utils mentioned above.    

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

    ls *.gz | cut -f 1 -d "_" | sort | uniq > samples.txt

3.Make an "ini" file for each of your samples.  You can read about the structure of this file and how it works in Meren's Illumina utilities page - see link above.  

    for i in `cat samples.txt`; do python ~/scripts/00_generate_config_files.py /workspace/shared/JLB_Meta_Sgun/ /workspace/shared/JLB_Meta_Sgun/ $i; done

4.Now run the iu-merge-paris or iu-filter-quality- on each sample, using the "ini" file created above.  In this example, we are merging pairs.  I'm allowing for three mismatches in each of the pairs because I know that quality isn't the best at the end of the read.  This way I'll take the base with the highest quality score at the merged location and I'll remove sequences that I know are overall not very good.  You can experiment with this by looking at the read quality using different values for the number of mismatches allowed.  I did this and I'm happy with 3.  

run one at a time which will be faster in the end but its a pain to execute each one separately

    iu-merge-pairs filename.ini --max-num-mismatches 3 --enforce-Q30-check -o filename

or you can run it in a for loop but only one will be processed at a time.

    for i in `cat samples.txt`; do iu-merge-pairs $i'.ini' --max-num-mismatches 3 --enforce-Q30-check -o $i; done

5.This will produce a merged.fa file for each sample and a bunch of awesome stats as well. Enjoy!


 
