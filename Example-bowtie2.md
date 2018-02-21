<blockquote class="warning">
    This tutorial works with slimm version 0.3.0 or higher. For earlier versions use <a href="../Example-bowtie2---old">the old tutorial</a> instead.
</blockquote>

1. Make a clean working directory and download and extract the SLIMM executable inside it. For example (on a Mac),  
 
        mkdir ~/slimm_tutorial
        cd ~/slimm_tutorial
        wget https://github.com/seqan/slimm/releases/download/v0.3.0/slimm-0.3.0-Mac-x86_64.zip
        unzip slimm-0.3.0-Mac-x86_64.zip
    
1. Download and extract the 5K version bowtie2 index (AB_5K_indexed_ref_genomes_bowtie2.zip) from [here](ftp.mi.fu-berlin.de/pub/dadi/slimm/). This bowtie2 index contains reference genome database of 4538 complete bacterial and archaeal genomes that spans around 2500 different species. For example,  

        wget http://ftp.mi.fu-berlin.de/pub/dadi/slimm/AB_5K_indexed_ref_genomes_bowtie2.zip
        unzip AB_5K_indexed_ref_genomes_bowtie2.zip 

1. Download the 5K version of SLIMM database (slimm_db_5K.sldb) from [here](http://ftp.mi.fu-berlin.de/pub/dadi/slimm/slimm_db_5K.sldb). For example, 

        wget http://ftp.mi.fu-berlin.de/pub/dadi/slimm/slimm_db_5K.sldb

1. Create two new directories with the name `alignment_files` `slimm_reports` and place your metagenomic sequencing reads under a directory named `mg_reads` . 

 Now you should have the following folder/directory structure in your working directory:

        Working Directory
          │
          ├── bin
          ├    ├── slimm (slimm binary executable)
          │
          ├── AB_5K_indexed_ref_genomes_bowtie2 (indexed reference genomes)
          ├    ├── AB_5K.1.bt2l
          ├    ├── AB_5K.2.bt2l  
          ├    ├── AB_5K.3.bt2l
          ├    ├── ...
          │
          ├── slimm_db_5K.sldb (SLIMM taxonomic database)
          │
          ├── alignment_files (alignment files will be stored here)
          │
          ├── slimm_reports (slimm taxonomic reports will be stored here)
          │
          ├── mg_reads (metagenomic sequencing reads) 
          ├    ├── SRR1748536_1.fastq
          ├    ├── SRR1748536_2.fastq

<blockquote class="warning">
    Bowtie2 version 2.2.0 or higher is required to handle the .bt2l large index files.
</blockquote>
<blockquote class="warning">
    Bowtie2 version 2.3.1 has some formatting problems while trying to output secondary alignments. Use earlier versions until this problem is resolved.
</blockquote>

1. Use bowtie2 to map the metagenomic reads against reference genomes and produce alignment files.

        bowtie2 -x .AB_5K_indexed_ref_genomes_bowtie2/AB_5K \
                -1 ./mg_reads/SRR1748536_1.fastq  \
                -2 ./mg_reads/SRR1748536_1.fastq  \
                -q --no-unal --mm -p 10 -k 60  \
                -S ./alignment_files/SRR1748536.sam

        [recomended] Alternatively we can directly pipe the output to samtools to save it as BAM format. 
        This is even faster than just writing into SAM files since it avoids a lot of IO operations. 
        And SLIMM performs slightly better with BAM format.  

        bowtie2 -x .AB_5K_indexed_ref_genomes_bowtie2/AB_5K \
                -1 ./mg_reads/SRR1748536_1.fastq \
                -2 ./mg_reads/SRR1748536_1.fastq \
                -q --no-unal --mm -p 10 -k 60 \
                2>./alignment_files/SRR1748536.txt | samtools view -bS - > ./alignment_files/SRR1748536.bam;

1. Run SLIMM on the output of the read mapper (SAM/BAM files)
  
        ./bin/slimm -w 1000 -o slimm_reports/ slimm_db_5K.sldb ./alignment_files/SRR1748536.bam

  you will find a taxonomic profile of your sample under the directory slimm_reports/ with the name `SRR1748536_profile.tsv`. The file contains multi-level taxonomic profile of the sample that SLIMM reported. The first column indicates the taxonomic rank for easy filtering.

  You can also tell SLIMM to report only a single rank using `-r` parameter. For example,

        ./bin/slimm -w 1000 -r species -o slimm_reports/ slimm_db_5K.sldb ./alignment_files/SRR1748536.bam

  Would generate species level report only.

  (see slimm --help for more details)
