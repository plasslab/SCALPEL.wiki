# SCALPEL application on DropSeq scRNA-seq - Neuronal differentiation [(Franz Ake et al)](https://www.biorxiv.org/content/10.1101/2024.06.21.600022v1)

## A. Input files

For the need of the analysis in this vignette, the scRNA-seq data used is a DropSeq dataset from the study from [Franz Ake et al](https://www.biorxiv.org/content/10.1101/2024.06.21.600022v1) on Human neuronal cells. The demo data contains Dropseq-tools processing results files for each sample iPSCs and NPCs (BAM file, index BAM file, DGE counts file).

For this analysis on 10X scRNA-seq, the related sample files can be downloaded here:
 - [FASTQ_FILES]()
 - [SAMPLES]()


## B. Configuration

1. Let's define the _**samplesheet.csv**_ file containing the path of the input samples files (Required):

```sh
iPSCs,/home/fake/FAKE/DATAS/NEURODIFF/FASTQs/iPSC3_lib_16058AAB_CTCTCTAC_read1_001.fastq.gz,/home/fake/FAKE/DATAS/NEURODIFF/FASTQs/iPSC3_lib_16058AAB_CTCTCTAC_read2_001.fastq.gz,/home/fake/FAKE/PROJECTS/BENCHMARKING/NEURODIFF/preprocessing/iPSC3.bam,/home/fake/FAKE/PROJECTS/BENCHMARKING/NEURODIFF/preprocessing/iPSC3.bam.bai,/home/fake/FAKE/PROJECTS/BENCHMARKING/NEURODIFF/preprocessing/iPSC3.counts.txt
NPCs,/home/fake/FAKE/DATAS/NEURODIFF/FASTQs/NPC3_lib_16057AAB_TAGGCATG_read1_001.fastq.gz,/home/fake/FAKE/DATAS/NEURODIFF/FASTQs/NPC3_lib_16057AAB_TAGGCATG_read2_001.fastq.gz,/home/fake/FAKE/PROJECTS/BENCHMARKING/NEURODIFF/preprocessing/NPC3.bam,/home/fake/FAKE/PROJECTS/BENCHMARKING/NEURODIFF/preprocessing/NPC3.bam.bai,/home/fake/FAKE/PROJECTS/BENCHMARKING/NEURODIFF/preprocessing/NPC3.counts.txt
```

2. Let's define the _**whitelist_samplesheet_barcodes.csv**_ containing the curated barcodes tags file path for each sample (Optional):

```sh
iPSCs,/data/fake_data/NEW/SCALPEL/DROPSQ/iPSCs.barcodes.txt
NPCs,/data/fake_data/NEW/SCALPEL/DROPSQ/NPCs.barcodes.txt
```

## C. Execution

1. Configurate Nextflow config file (_**SCALPEL/nextflow.config**_) according to desired parameters :

```sh
/* Define Nextflow configuration settings for SCALPEL pipeline execution */
/* ===================================================================== */


/* -> Processes
================
*/

/* Enter here the desired Nextflow parameters for execution (see https://www.nextflow.io/docs/latest/index.html)*/

/* global parameters for execution */

executor {
    name = 'local'               /* Adjust as needed */
    cpus = 60                    /* Adjust as needed */
}


/* Parameters by process */
process {
    time = '120 m'

    withLabel: big_mem {
        cpus = 4
    }

    withLabel: small_mem {
        cpus = 2
    }
}
```
2. Run **SCALPEL**

```sh
nextflow run -resume SCALPEL/main.nf \
    --sequencing dropseq \
    --samplesheet samplesheet.csv \
    --transcriptome gencode.v41.transcripts.fa \
    --gtf gencode.v41.annotation.gtf \
    --ipdb hg38.polyA.track \
    --barcodes whitelist_samplesheet_barcodes.csv \
```
