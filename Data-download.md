## Somatic mutation data

In order to **download somatic mutation data**, please head to [zenodo](https://zenodo.org/record/7822002) and press download:

![zenodo](https://github.com/McGranahanLab/LCCE_workshop_2023/blob/master/support_illustrations/zenodo.png)

The archive `figurecode.zip` will be downloaded, please unzip it. It will produce the folder `figurecode`. While the folder contains a multitude of files, we believe a handful of them can go a long way in terms of hypothesis generation:

* Clinical data: 20221109_TRACERx421_all_patient_df.rds
* Pathology data : 20221109_TRACERx421_all_tumour_df.rds
* Somatic single point mutations and small indels (per tumor): 20221109_TRACERx421_mutation_table.fst
* Somatic single point mutations and small indels (per region): 20221123_TRACERx421_mutation_table_region.fst
* Somatic copy number alterations: 20221109_TRACERx421_scna_table.fst
* Mutational signature: 20221110_TRACERx421_mutationSignature_counts.rds and 20221110_TRACERx421_mutationSignature_weights.rds

> Coordinates of mutations and CNAs in all listed files are in hg19.

________________________________________
## Tumor and normal expression data
In order to **download tumor and normal expression data**, please head to [zenodo](https://zenodo.org/record/7819449) and press download:

![zenodo_transcriptomics](https://github.com/McGranahanLab/LCCE_workshop_2023/blob/master/support_illustrations/zenodo_transcriptomics.png)

The archive `transcriptomics_scripts_data_20230330.zip` will be downloaded, please unzip it. It will produce the folder `transcriptomics_scripts_data_updated`. We suggest following data to be used during the workshop:

* Normalized mRNA expression counts for tumor and normal samples: 2022-10-18_vst_counts.fst
