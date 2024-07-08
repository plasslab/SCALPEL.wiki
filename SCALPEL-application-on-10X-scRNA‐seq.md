# SCALPEL application on 10X scRNA-seq - SPERMATOGENESIS on Mouse [(Lukassen et al)](https://pubmed.ncbi.nlm.nih.gov/30204153/)


## A. Input files

For the need of the analysis in this vignette, the scRNA-seq data used is a 10X dataset from the study from [Winterpacht A, Lukassen](https://pubmed.ncbi.nlm.nih.gov/30204153/) on Mouse spermatogenesis. The demo data is 10X processed folder containing a BAM file with aligned reads from the published from GEO.

For this analysis on 10X scRNA-seq, the related sample files can be downloaded here:
 - [FASTQ_FILES]()
 - [CELLRANGER_REPOSITORY](https://drive.bio.idibell.cat/index.php/s/eoYbCKA48eZXMDK)

## B. Configuration

1. Let's define the _**samplesheet.csv**_ file containing the path of the input samples files (Required):

```sh
SRR6129050,/data/fake_data/DATAS/GSE104556/FASTQs/SRR6129050_S1_L001_R1_001.fastq.gz,/data/fake_data/DATAS/GSE104556/FASTQs/SRR6129050_S1_L001_R2_001.fastq.gz,/data/fake_data/DATAS/GSE104556/SAMPLES/SRR6129050/
SRR6129051,/data/fake_data/DATAS/GSE104556/FASTQs/SRR6129051_S1_L001_R1_001.fastq.gz,/data/fake_data/DATAS/GSE104556/FASTQs/SRR6129051_S1_L001_R2_001.fastq.gz,/data/fake_data/DATAS/GSE104556/SAMPLES/SRR6129051/
```

2. Let's define the _**whitelist_samplesheet_barcodes.csv**_ containing the curated barcodes tags file path for each sample (Optional):

```sh
SRR6129050,/data/fake_data/NEW/SCALPEL/10X/SRR6129050_curatedBarcodes.txt
SRR6129051,/data/fake_data/NEW/SCALPEL/10X/SRR6129051_curatedBarcodes.txt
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
    --sequencing chromium \
    --samplesheet samplesheet.csv \
    --transcriptome gencode.vM10.transcripts.fa \
    --gtf gencode.vM10.annotation.gtf \
    --ipdb mm10.polyA.track \
    --barcodes whitelist_samplesheet_barcodes.csv \
```
