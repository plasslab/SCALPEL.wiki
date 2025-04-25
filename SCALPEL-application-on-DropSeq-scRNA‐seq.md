# SCALPEL application on DropSeq scRNA-seq - Neuronal differentiation [(Franz Ake et al)](https://www.biorxiv.org/content/10.1101/2024.06.21.600022v1)

## A. Input files

For the need of the analysis in this vignette, the scRNA-seq data used is a DropSeq dataset from the study from [Franz Ake et al](https://www.biorxiv.org/content/10.1101/2024.06.21.600022v1) on Human neuronal cells.

The full dataset is publicly available on GEO at accession [GSE268222](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE268222).

The demo data contains Dropseq-tools processing results files for each sample iPSCs and NPCs (BAM file, index BAM file, DGE counts file).
the related sample files can be downloaded here:
 - [FASTQ_FILES](https://data.cyverse.org/dav-anon/iplant/home/franzx5/demo_Dropseq_data_NEURODIFF/FASTQ_files.tar.gz)
 - [SAMPLES](https://data.cyverse.org/dav-anon/iplant/home/franzx5/demo_Dropseq_data_NEURODIFF/SAMPLES.tar.gz)

## B. Genome reference files

The following reference files are required to run SCALPEL. You can download them from the main [SCALPEL GitHub](https://github.com/plasslab/SCALPEL) page or with the links below:
 - [GENCODE.v41.annotation.gtf](https://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_41/gencode.v41.annotation.gtf.gz)
 - [GENCODE.v41.transcript.fa](https://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_41/gencode.v41.transcripts.fa.gz)
 - [Human Internal priming site reference](https://data.cyverse.org/dav-anon/iplant/home/franzx5/Scalpel_docs/databases/GRCh38_2020_A_polyA.track.tar.gz)

## C. Configuration

1. Let's define the _**samplesheet.csv**_ file containing the path of the input samples files ([--samplesheet] - Required):

```rmd
| SAMPLEID | R1.FASTQ | R2.FASTQ | SAMPLE.BAM | SAMPLE.BAM.BAI | SAMPLE.COUNTS.TXT |
| -------- | -------- | -------- | ---------- | -------------- | ----------------- |
| ID_NAME  |   PATH   |   PATH   |     PATH   |      PATH      |        PATH       |
```
Ex:
```csv
> cat samplesheet.csv
iPSCs,/home/fake/FAKE/DATAS/NEURODIFF/FASTQs/iPSC3_lib_16058AAB_CTCTCTAC_read1_001.fastq.gz,/home/fake/FAKE/DATAS/NEURODIFF/FASTQs/iPSC3_lib_16058AAB_CTCTCTAC_read2_001.fastq.gz,/home/fake/FAKE/PROJECTS/BENCHMARKING/NEURODIFF/preprocessing/iPSC3.bam,/home/fake/FAKE/PROJECTS/BENCHMARKING/NEURODIFF/preprocessing/iPSC3.bam.bai,/home/fake/FAKE/PROJECTS/BENCHMARKING/NEURODIFF/preprocessing/iPSC3.counts.txt
NPCs,/home/fake/FAKE/DATAS/NEURODIFF/FASTQs/NPC3_lib_16057AAB_TAGGCATG_read1_001.fastq.gz,/home/fake/FAKE/DATAS/NEURODIFF/FASTQs/NPC3_lib_16057AAB_TAGGCATG_read2_001.fastq.gz,/home/fake/FAKE/PROJECTS/BENCHMARKING/NEURODIFF/preprocessing/NPC3.bam,/home/fake/FAKE/PROJECTS/BENCHMARKING/NEURODIFF/preprocessing/NPC3.bam.bai,/home/fake/FAKE/PROJECTS/BENCHMARKING/NEURODIFF/preprocessing/NPC3.counts.txt
```

(Optional) Let's define the _**whitelist_samplesheet_barcodes.csv**_ containing the curated barcodes tags file path for each sample ([--barcodes]):

```rmd
| SAMPLEID | SAMPLE.BARCODE.TXT |
| -------- | ------------------ |
|  ID_NAME |       PATH         |
```
Ex:
```csv
> cat whitelist_samplesheet_barcodes.csv
iPSCs,/data/fake_data/NEW/SCALPEL/DROPSQ/iPSCs.barcodes.txt
NPCs,/data/fake_data/NEW/SCALPEL/DROPSQ/NPCs.barcodes.txt
```

## C. Execution

1. Run **SCALPEL**

```sh
nextflow run -resume SCALPEL/main.nf \
    --sequencing dropseq \
    --samplesheet samplesheet.csv \
    --transcriptome gencode.v41.transcripts.fa \
    --gtf gencode.v41.annotation.gtf \
    --ipdb hg38.polyA.track \
    --barcodes whitelist_samplesheet_barcodes.csv \
```

(Optional)... Running configuration can be managed by modifying the nextflow config file (_**SCALPEL/nextflow.config**_) within SCALPEL repository according to desired parameters :

```groovy
/* Define Nextflow configuration settings for SCALPEL pipeline execution */
/* ===================================================================== */

/* -> Processes */

/* Enter here the desired Nextflow parameters for execution (see https://www.nextflow.io/docs/latest/index.html)*/
/* global parameters for execution */
executor {
    name = 'local'               /* Adjust as needed */
    cpus = 64                    /* Adjust as needed */
}

/* Parameters by process */
process {
    time = '120 m'

    withLabel: bulk_quantification {
        memory = '32 GB'
        cpus = 16
    }

    withLabel: salmon_indexing {
        memory = '64 GB'
        cpus = 16
        time = '2h'
    }

    withLabel: samples_loading {
        memory = '64 GB'
        cpus = 16
        time = '2h'
    }

    withLabel: probability_processing {
        memory = '20 GB'
        cpus = 16
    }

    withLabel: em_algorithm {
        memory= '2 GB'
        cpus = 2
        maxForks = 50
    }

    withLabel: big_mem {
        cpus = 4
        memory = '8 GB'
    }

    withLabel: small_mem {
        cpus = 2
        memory = '2 GB'
    }
}

/* Apptainer support */
// If using Apptainer container, insert to runOption SCALPEL local path ; Ex: runOptions = "--bind PATH_TO_SCALPEL_REPO:PATH_TO_SCALPEL_REPO"
apptainer {
    enabled = true
    autoMounts = true
    runOptions = "--bind /home/fake/CEPH/TESTS/src/SCALPEL:/home/fake/CEPH/TESTS/src/SCALPEL"
}
```

Upon completion, SCALPEL generates a results/ directory containing intermediate, configuration, and final output files.