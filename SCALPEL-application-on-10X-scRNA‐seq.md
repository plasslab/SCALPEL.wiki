# SCALPEL application on 10X scRNA-seq - SPERMATOGENESIS on Mouse [(Lukassen et al)](https://pubmed.ncbi.nlm.nih.gov/30204153/)


## A. Input files

This vignette demonstrates how to apply SCALPEL to 10X Genomics single-cell RNA-seq data derived from mouse spermatogenesis, originally published by [Winterpacht A, Lukassen](https://pubmed.ncbi.nlm.nih.gov/30204153/) on Mouse spermatogenesis.

The full dataset is publicly available on GEO at accession [GSE104556](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE104556).

SCALPEL requires as input for the SAMPLES, the FASTQ files and the default CellRanger repository containing the indexed BAM file.
For the purpose of this demonstration, we provide a subset of the original data:
 - [FASTQ_FILES](https://zenodo.org/records/15664563/files/FASTQ_files.tar.gz?download=1)
 - [CELLRANGER_REPOSITORY](https://zenodo.org/records/15664563/files/10XChromium_repo.tar.gz?download=1)

```rmd
wget -O FASTQ_files.tar.gz https://zenodo.org/records/15664563/files/FASTQ_files.tar.gz?download=1
wget -O 10XChromium_repo.tar.gz https://zenodo.org/records/15664563/files/10XChromium_repo.tar.gz?download=1
```

## B. Genome reference files

The following reference files are required to run SCALPEL. You can download them from the main [SCALPEL GitHub](https://github.com/plasslab/SCALPEL) page or with the links below:
 - [GENCODE.vM21.annotation.gtf](https://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_mouse/release_M21/gencode.vM21.annotation.gtf.gz)
 - [GENCODE.vM21.transcript.fa](https://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_mouse/release_M21/gencode.vM21.transcripts.fa.gz)
 - [Mouse Internal priming site reference](https://zenodo.org/records/15664563/files/mm10_polya.track.tar.gz?download=1)

```rmd
wget https://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_mouse/release_M21/gencode.vM21.annotation.gtf.gz
wget https://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_mouse/release_M21/gencode.vM21.transcripts.fa.gz
wget -O mm10_polya.track.tar.gz https://zenodo.org/records/15664563/files/mm10_polya.track.tar.gz?download=1
```

## C. Configuration

1. Let's define the _**samplesheet.csv**_ file containing the path of the input samples files ([--samplesheet] - Required):

Ex:
```csv
> cat samplesheet.csv
SRR6129050,/data/fake_data/DATAS/GSE104556/FASTQs/SRR6129050_S1_L001_R1_001.fastq.gz,/data/fake_data/DATAS/GSE104556/FASTQs/SRR6129050_S1_L001_R2_001.fastq.gz,/data/fake_data/DATAS/GSE104556/SAMPLES/SRR6129050/
SRR6129051,/data/fake_data/DATAS/GSE104556/FASTQs/SRR6129051_S1_L001_R1_001.fastq.gz,/data/fake_data/DATAS/GSE104556/FASTQs/SRR6129051_S1_L001_R2_001.fastq.gz,/data/fake_data/DATAS/GSE104556/SAMPLES/SRR6129051/
```

(Optional) Let's define the _**whitelist_samplesheet_barcodes.csv**_ containing the curated barcodes tags file path for each sample ([--barcodes]):

Ex:
```csv
> cat whitelist_samplesheet_barcodes.csv
SRR6129050,/data/fake_data/NEW/SCALPEL/10X/SRR6129050_curatedBarcodes.txt
SRR6129051,/data/fake_data/NEW/SCALPEL/10X/SRR6129051_curatedBarcodes.txt
```


## C. Execution

1. Run **SCALPEL**

```sh
nextflow run -resume SCALPEL/main.nf \
    --sequencing chromium \
    --samplesheet samplesheet.csv \
    --transcriptome gencode.vM21.transcripts.fa \
    --gtf gencode.vM21.annotation.gtf \
    --ipdb mm10.polyA.track \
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