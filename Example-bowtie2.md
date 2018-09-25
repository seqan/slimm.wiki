<blockquote class="warning">
    This tutorial works with slimm version 0.3.0 or higher. For earlier versions use <a href="Example--bowtie2-mapper---old">the old tutorial</a> instead.
</blockquote>

1. Install slimm using your method of choice. We recommend conda. `conda install -c bioconda slimm`

    Other choices are:
    - Download pre-compiled [Binaries](https://github.com/seqan/slimm/releases/latest) or
    - [Build from source](Build-from-source).

1. Create a fresh directory called _slimm_tutorial_

        mkdir ~/slimm_tutorial
        cd ~/slimm_tutorial

1. Download and extract the viruses only version bowtie index (V_genomes_indices_20180924_botwtie.zip) from [here](http://ftp.mi.fu-berlin.de/pub/dadi/slimm/). _This botwtie index contains reference genome database of different viral species._

        wget https://ftp.mi.fu-berlin.de/pub/dadi/slimm/V_genomes_indices_20180924_bowtie.zip
        unzip V_genomes_indices_20180924_botwtie.zip

1. Download the corresponding SLIMM database (slimm_db_20180924.sldb) from [here](http://ftp.mi.fu-berlin.de/pub/dadi/slimm/slimm_db_20180924.sldb). _The same SLIMM database can be used for other groups such as Archea Bacteria Fungi and Viral as well as their combinations._

        wget https://ftp.mi.fu-berlin.de/pub/dadi/slimm/slimm_db_20180924.sldb

1. Create two new directories with the name `alignment_files` `slimm_reports` and place your metagenomic sequencing reads under a directory named `mg_reads` . _If you don't have one yet, you may download [SRR1057982](https://ftp.mi.fu-berlin.de/pub/dadi/slimm/SRR1057982.fastq.gz) and use it._
Now you should have the following folder/directory structure in your working directory:

          Working Directory
          │
          ├── V_genomes_indices_20180924_botwtie (indexed reference genomes)
          ├    ├── V_genomes.1.bt2l
          ├    ├── V_genomes.2.bt2l
          ├    ├── V_genomes.3.bt2l
          ├    ├── ...
          │
          ├── slimm_db_20180924.sldb (SLIMM taxonomic database)
          │
          ├── alignment_files (alignment files will be stored here)
          │
          ├── slimm_reports (slimm taxonomic reports will be stored here)
          │
          ├── mg_reads (metagenomic sequencing reads)
          ├    ├── SRR1748536_1.fastq
          ├    ├── SRR1748536_2.fastq

1. Use botwtie-mapper to map the metagenomic reads against reference genomes and produce alignment files.

        bowtie2 -x .V_genomes_indices_20180924_botwtie/V_genomes \
                -1 ./mg_reads/SRR1748536_1.fastq  \
                -2 ./mg_reads/SRR1748536_1.fastq  \
                -q --no-unal --mm -p 10 -k 60  \
                -S ./alignment_files/SRR1748536.sam

1. Run SLIMM on the output of the read mapper (SAM/BAM files)

        slimm -w 1000 \
              -o slimm_reports/ \
               slimm_db_20180924.sldb \
               alignment_files/SRR1748536.bam

  You will find a taxonomic profile of your sample under the directory slimm_reports/ with the name `SRR1748536_profile.tsv`. The file contains a multi-level taxonomic profile of the sample that SLIMM reported. The first column indicates the taxonomic rank for easy filtering.

  You can also tell SLIMM to report only a single rank using `-r` parameter. For example,

        slimm -w 1000 -r species \
              -o slimm_reports/ \
               slimm_db_20180924.sldb \
               alignment_files/SRR1748536.bam

  Would generate species level report only.

  (see slimm --help for more details)
