# SCALPEL application on DropSeq scRNA-seq - Neuronal differentiation [(Franz Ake et al)](https://www.biorxiv.org/content/10.1101/2024.06.21.600022v1)

## A. Input files

For the need of the analysis in this vignette, the scRNA-seq data used is a DropSeq dataset from the study from [Franz Ake et al](https://www.biorxiv.org/content/10.1101/2024.06.21.600022v1) on Human neuronal cells.

The full dataset is publicly available on GEO at accession [GSE268222](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE268222).

The demo data contains Dropseq-tools processing results files for each sample iPSCs and NPCs (BAM file, index BAM file, DGE counts file).
the related sample files can be downloaded here:
 - [FASTQ_FILES](https://zenodo.org/records/15717592/files/FASTQ_files.tar.gz?download=1)
 - [SAMPLES](https://zenodo.org/records/15717592/files/MINIMAL_SAMPLES.tar.gz?download=1)

```rmd
wget -O FASTQ_files.tar.gz https://zenodo.org/records/15717592/files/FASTQ_files.tar.gz?download=1
wget -O SAMPLES.tar.gz https://zenodo.org/records/15717592/files/MINIMAL_SAMPLES.tar.gz?download=1
```

## B. Genome reference files

The following reference files are required to run SCALPEL. You can download them from the main [SCALPEL GitHub](https://github.com/plasslab/SCALPEL) page or with the links below:
 - [GENCODE.v41.annotation.gtf](https://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_41/gencode.v41.annotation.gtf.gz)
 - [GENCODE.v41.transcript.fa](https://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_41/gencode.v41.transcripts.fa.gz)
 - [Human Internal priming site reference](https://zenodo.org/records/15717592/files/hg38_ipriming_sites.bed.tar.gz?download=1)

```rmd
wget https://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_41/gencode.v41.annotation.gtf.gz
wget https://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_41/gencode.v41.transcripts.fa.gz
wget -O hg38_ipriming_sites.bed.tar.gz https://zenodo.org/records/15717592/files/hg38_ipriming_sites.bed.tar.gz?download=1
```


Optionally, you can avoid downloading the reference GTF file, and provide a direct URL link from GENCODE to SCALPEL.\
_Ex:_\
**--gtf** _https://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_41/gencode.v41.annotation.gtf.gz_

## C. Configuration

1. Let's define a _*.csv_ file containing the path for all the input samples files ([**--samplesheet**] - Required):\
It should contain the following information:
 - SAMPLE_ID
 - path_TO_SAMPLE_R1_FASTQ_FILE
 - path_TO_SAMPLE_R2_FASTQ_FILE
 - path_TO_SAMPLE_BAM_FILE
 - path_TO_SAMPLE_DGE_COUNT_MATRIX_FILE

_Ex:_
```csv
> cat samplesheet.csv
hiPSCs,/workspaces/SCALPEL/dropseq_testing/FASTQ_files/NPCs_2000000_lib_16057AAB_TAGGCATG_read1_001.fastq.gz,/workspaces/SCALPEL/dropseq_testing/FASTQ_files/NPCs_2000000_lib_16057AAB_TAGGCATG_read2_001.fastq.gz,/workspaces/SCALPEL/dropseq_testing/MINIMAL_SAMPLES/hiPSCs_0_03.bam,/workspaces/SCALPEL/dropseq_testing/MINIMAL_SAMPLES/hiPSCs.counts.txt
NPCs,/workspaces/SCALPEL/dropseq_testing/FASTQ_files/hiPSCs_2000000_lib_16058AAB_CTCTCTAC_read1_001.fastq.gz,/workspaces/SCALPEL/dropseq_testing/FASTQ_files/hiPSCs_2000000_lib_16058AAB_CTCTCTAC_read2_001.fastq.gz,/workspaces/SCALPEL/dropseq_testing/MINIMAL_SAMPLES/NPCs_0_03.bam,/workspaces/SCALPEL/dropseq_testing/MINIMAL_SAMPLES/NPCs.counts.txt
```

(**Optional**) If interested to work only on a defined set of cell barcodes in the sample, please define a _**whitelist_samples_barcodes.csv**_ containing the curated barcodes tags file path for each sample (option [**--barcodes**] on SCALPEL):

_Ex:_
```csv
> cat whitelist_samplesheet_barcodes.csv
iPSCs,/data/fake_data/NEW/SCALPEL/DROPSQ/iPSCs.barcodes.txt
NPCs,/data/fake_data/NEW/SCALPEL/DROPSQ/NPCs.barcodes.txt
```

## C. Execution

1. Run **SCALPEL**

SCALPEL can be executed using Nextflow with Conda for environment management.

**Option1 (Automatic install of required packages): provide _SCALPEL/requirement.yml_ during Nextflow execution** 

```sh
> nextflow run -resume SCALPEL/main.nf \
    --sequencing dropseq \
    --samplesheet samplesheet.csv \
    --transcriptome gencode.v41.transcripts.fa \
    --gtf gencode.v41.annotation.gtf \
    --ipdb hg38_ipriming_sites.bed.tar.gz \
    --barcodes whitelist_samplesheet_barcodes.csv \
    -with-conda SCALPEL/requirements.yml
```

**Option2 (Create and activate CONDA or MAMBA environment using SCALPEL/requirements.yml)**

```sh
> conda env create --file SCALPEL/requirements.yml
> conda activate scalpelEnv
> nextflow run -resume SCALPEL/main.nf \
    --sequencing dropseq \
    --samplesheet samplesheet.csv \
    --transcriptome gencode.v41.transcripts.fa \
    --gtf gencode.v41.annotation.gtf \
    --ipdb hg38_ipriming_sites.bed.tar.gz \
    --barcodes whitelist_samplesheet_barcodes.csv
```

**Option3 (Download and use an Apptainer image encapsulating the installed packages with Nextflow)**

```sh
> nextflow run -resume SCALPEL/main.nf \
    --sequencing dropseq \
    --samplesheet samplesheet.csv \
    --transcriptome gencode.v41.transcripts.fa \
    --gtf gencode.v41.annotation.gtf \
    --ipdb hg38_ipriming_sites.bed.tar.gz \
    --barcodes whitelist_samplesheet_barcodes.csv \
    -with-apptainer SCALPEL.apptainer
```


Running configuration can be managed by modifying the nextflow config file (_**SCALPEL/nextflow.config**_) within SCALPEL repository according to desired parameters.

Upon completion, SCALPEL generates a results/ directory containing intermediate, configuration, and final output files.