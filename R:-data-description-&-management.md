# Required software and packages  
In order to load the data into R, perform minimal data wrangling and visualization, we reccomend using `data.table`, `dplyr`, `fst`, `ggplot2` and `ggvenn` packages freely avaible from CRAN. But please do feel free to use any packages you are used to or find helpful!

```R
suppressWarnings(suppressPackageStartupMessages(library(data.table)))
suppressWarnings(suppressPackageStartupMessages(library(dplyr)))
suppressWarnings(suppressPackageStartupMessages(library(fst)))
suppressWarnings(suppressPackageStartupMessages(library(ggplot2)))
suppressWarnings(suppressPackageStartupMessages(library(ggvenn)))
```

# Clinical data

## Reading data into R 
TRACERx cohort consists of 421 patients. Each line in this dataframe corresponds to one of these patients, reporting clinical data.

```R
clinical_df = readRDS('figurecode/data/20221109_TRACERx421_all_patient_df.rds')
# rename columns to match ones in mutation table and cna.
# Please do not skip this step
colnames(clinical_df) = gsub('^cruk_id$', 'patient_id', colnames(clinical_df))
# remove excess columns, please do not skip this step
clinical_df$tumour_id_muttable_cruk = NULL
clinical_df$tumour_id_per_patient = NULL
clinical_df$PL_per_patient = NULL
clinical_df$margin_status_per_patient = NULL
clinical_df$histology_lesion1_merged = NULL
```

## Column description

```R
head(clinical_df)
```

<table class="dataframe"> 
<thead>
	<tr><th></th><th scope=col>patient_id</th><th scope=col>age</th><th scope=col>sex</th><th scope=col>ethnicity</th><th scope=col>cigs_perday</th><th scope=col>years_smoking</th><th scope=col>packyears</th><th scope=col>smoking_status_merged</th><th scope=col>is.family.lung</th><th scope=col>ECOG_PS</th><th scope=col>⋯</th><th scope=col>os_time</th><th scope=col>cens_dfs</th><th scope=col>dfs_time</th><th scope=col>cens_dfs_any_event</th><th scope=col>dfs_time_any_event</th><th scope=col>cens_lung_event</th><th scope=col>lung_event_time</th><th scope=col>Relapse_cat</th><th scope=col>Relapse_cat_new</th><th scope=col>tx100</th></tr>
</thead>
<tbody>
	<tr><th scope=row>1</th><td>CRUK0034</td><td>68</td><td>Female</td><td>White- Irish  </td><td>20.0</td><td>35</td><td> 35.000</td><td>Ex-Smoker</td><td> TRUE</td><td>0</td><td>⋯</td><td>1849</td><td>0</td><td>1849</td><td>0</td><td>1849</td><td>0</td><td>1849</td><td>NA                 </td><td>No rec       </td><td> TRUE</td></tr>
	<tr><th scope=row>2</th><td>CRUK0150</td><td>81</td><td>Male  </td><td>White- British</td><td>44.5</td><td>49</td><td>109.025</td><td>Ex-Smoker</td><td>FALSE</td><td>0</td><td>⋯</td><td>1362</td><td>1</td><td>1362</td><td>1</td><td>1362</td><td>0</td><td>1362</td><td>NA                 </td><td>No rec       </td><td>FALSE</td></tr>
	<tr><th scope=row>3</th><td>CRUK0159</td><td>60</td><td>Male  </td><td>White- British</td><td>20.0</td><td>38</td><td> 38.000</td><td>Smoker   </td><td>FALSE</td><td>0</td><td>⋯</td><td>2224</td><td>1</td><td>2224</td><td>1</td><td>1935</td><td>0</td><td>2224</td><td>Second primary lung</td><td>No rec       </td><td>FALSE</td></tr>
	<tr><th scope=row>4</th><td>CRUK0090</td><td>65</td><td>Male  </td><td>White- British</td><td>10.0</td><td>35</td><td> 17.500</td><td>Ex-Smoker</td><td>FALSE</td><td>1</td><td>⋯</td><td>2365</td><td>1</td><td>1143</td><td>1</td><td>1143</td><td>1</td><td>1143</td><td>Intrathoracic      </td><td>Intrathoracic</td><td> TRUE</td></tr>
	<tr><th scope=row>5</th><td>CRUK0045</td><td>85</td><td>Male  </td><td>White- British</td><td>10.0</td><td>25</td><td> 12.500</td><td>Ex-Smoker</td><td>FALSE</td><td>1</td><td>⋯</td><td> 986</td><td>1</td><td> 917</td><td>1</td><td> 917</td><td>1</td><td> 917</td><td>Intrathoracic      </td><td>Intrathoracic</td><td> TRUE</td></tr>
	<tr><th scope=row>6</th><td>CRUK0076</td><td>63</td><td>Male  </td><td>White- British</td><td>40.0</td><td>51</td><td>102.000</td><td>Smoker   </td><td>FALSE</td><td>1</td><td>⋯</td><td>1934</td><td>0</td><td>1934</td><td>0</td><td>1934</td><td>0</td><td>1934</td><td>NA                 </td><td>No rec       </td><td> TRUE</td></tr>
</tbody>
</table>

* `patient_id` : unique patient identifier
* `age` : age of the patient
* `sex` : sex of the patient
* `ethnicity` : ethnicity of the patient
* `cigs_perday` : number of cigarettes smoked per day. There are non integer values because some patients smoke cigars or pipes, whose amount was converted to the equivalent in cigarette counts. One cigar is assumed to be equivalent to approximately 1.5 cigarettes, and for pipes, one bowl of tobacco is equivalent to 2.5 cigarettes, following the table presented [here](https://gpnotebook.com/simplepage.cfm?ID=x20070115071949295600) for conversions.
* `years_smoking` : number of years the patient has been smoking.
* `packyears` :  number of cigarette packs smoked per year.
* `smoking_status_merged` : smoking status of the patient. Can be one of `Ex-Smoker`,`Smoker`, `Never Smoked`.
* `is.family.lung` : logical indicating whether there is a history of lung cancer in the family.
* `ECOG_PS` : the ECOG Performance Status Scale (how the disease impacts a patient’s daily living abilities), see [here](https://ecog-acrin.org/resources/ecog-performance-status/) for details.
* `pathologyTNM` : tumor stage identified from pathology report. One of `IA`, `IB`, `IIA`, `IIB`, `IIIA`, `IIIB`.
* `pT_stage_per_lesion` : tumor stage, please see [CRUK TNM staging page](https://www.cancerresearchuk.org/about-cancer/lung-cancer/stages-types-grades/tnm-staging) for the detailed description
* `pN_stage_per_lesion` : lymph node stage, please see [CRUK TNM staging page](https://www.cancerresearchuk.org/about-cancer/lung-cancer/stages-types-grades/tnm-staging) for the detailed description
* `LVI_per_patient` : if patient had lymphovascular invasion (LVI)
* `size_pathology_per_patient` : size of the tumor, in mm
* `Surgery_type` : surgery performed on patient. Can be one of `Lobectomy`,`Segmentectomy`, `wedge resection`, `Bilobectomy`, `Pneumonectomy`, `Lobectomy and wedge resection`, `Lingulectomy`.
* `histology_lesion1` : histological subtype of the first lesion, one of `Invasive adenocarcinoma`, `LCNEC`, `Squamous cell carcinoma`,`Pleomorphic carcinoma`, `Adenosquamous carcinoma`, `Carcinosarcoma`, `combined LUAD and LCNEC`, `Large cell carcinoma`, `Collision LUAD and LUSC`
* `lesion1_sampled` : logical indicator whether first lesion was sampled
* `histology_lesion2` : histological subtype of the second lesion, one of `Minimally invasive adenocarcinoma`, `Lesion1: collision tumour`, `Invasive adenocarcinoma`, `Unknown`, `Squamous cell carcinoma`, `Carcinoid` (when sampled)
* `lesion2_sampled` : logical indicator whether second lesion was sampled
* `histology_multi_full` : tumor histology. One of `LUAD`, `Other`, `LUSC`, `LUADx2`, `LUAD&LUSC`, `Other&Unknown`, `LUAD&Other`, `LUSC&Other`, `LUADx3`
* `histology_multi_full_genomically.confirmed` : genomically determined tumor histology. One of `LUAD`, `LUSC`, `LUAD&LUSC`, `LUADx2`, `Other`, `LUAD&Other`, `LUADx3`
* `LUAD_pred_subtype` :  for LUAD samples, this column contains the tissue architecture growth pattern. Such patterns are inferred from diagnostic H&E slides, and they can be divided in two categories: low-grade (lepidic, mid grade, papillary and acinar) and high-grade (cribriform, micropapillary and solid).
* `adjuvant_treatment_YN` : can either be `No adjuvant` or `Adjuvant` based on whether the patient received adjuvant treatment
* `adjuvant_treatment_given` : which adjuvant treatment was given to the patient. It can be one of `Platinum chemo`, `Radiotherapy` and `Platinum chemo/radiotherapy`. For patients who did not receive adjuvant treatment, this column is NA.
* `num_cycle_na.added` : number of cycles of adjuvant treatment given to the patient. For those who did not receive AT, this column is equal to 0.
* `CHMPlatDgName_cleaned` : name of the chemotherapy platinum agent used in each AT cycle. The drug names for each cycle are separated by ';', e.g., `Cisplatin;Carboplatin`.
* `CHMOthDgName_cleaned` : name of the second chemotherapy drug given in combination with the platinum agent. Drug names in each cycle are separated by ';'.
* `AdjRadStartTime_manual` : time when adjuvant radiotherapy started (when applicable)
* `AdjRadEndTime_manual` : end time point of the adjuvant radiotherapy (when applicable)
* `Recurrence_time_use` : time when recurrence was confirmed
* `newPrim_time_use` : time when a new primary tumour was detected.
* `first_dfs_any_event_rec.or.new.primary` : whether this patient underwent a recurrence event or developed a new primary tumour. There are 41 new primaries, and 5 of them developed a recurrence.
* `first_event_during_followup` : one of `Death`, `new_primary`, `recurrence` and `recurrence (death)`.
* `cens_os` : indicates, if patient was censored for computations of overall survival (OS)
* `os_time` : overall survival time
* `cens_dfs` : indicates, if patient was censored due to death (`1`) or not (`0`)
* `dfs_time` : death time
* `cens_dfs_any_event` : indicates, if an event occured (`1`) for a patient censored due to death or not (`0`)
* `dfs_time_any_event` : time of a event which occured for a patient censored due to death
* `cens_lung_event` : indicates, if a lung-related event occured (`1`) for a censored patient censored due to death or not (`0`)
* `lung_event_time` : time of a lung-related event which occured for a censored patient
* `Relapse_cat` : physical location of relapse tumor, one of `Second primary lung`, `Intrathoracic`, `Intra & Extra`, `Other second primary`, `Extrathoracic`, `Missing data`
* `Relapse_cat_new` : updated physical location of relapse tumor, one of `No rec`, `Intrathoracic`, `Intra & Extra`, `Extrathoracic`, `Unknown Site`
* `tx100` : logical indicator of patient's participation in TRACERx 100 cohort

##  Overview plots
Let's have a look at patients' distribution across age, sex, ethnicity, number of cigarettes per day and overall pack years

```R
ggplot(data = clinical_df, aes(x = age)) + 
       geom_histogram(binwidth = 1) + 
       ylab('Number of patients') +
       ggtitle("patients' distribution across age") +
       theme_classic(base_size = 20)
```
<img src="https://github.com/McGranahanLab/LCCE_workshop_2023/blob/master/support_illustrations/R/output_20_0.png" data-canonical-src="https://github.com/McGranahanLab/LCCE_workshop_2023/blob/master/support_illustrations/R/output_20_0.png" width="400" height="400" />

```R
ggplot(data = as.data.table(clinical_df)[,.N, by = sex], 
       aes(x = sex, y = N, fill = sex, label = N)) + 
       geom_text(vjust = -1, size = 4) +
       geom_bar(stat = "identity") + 
       ylab('Number of patients') +
       ggtitle("patients' distribution across sex") +
       theme_classic(base_size = 20)
```
<img src="https://github.com/McGranahanLab/LCCE_workshop_2023/blob/master/support_illustrations/R/output_21_0.png" data-canonical-src="https://github.com/McGranahanLab/LCCE_workshop_2023/blob/master/support_illustrations/R/output_21_0.png" width="400" height="400" />

```R
patient_by_ethnicity = as.data.table(clinical_df)
patient_by_ethnicity = patient_by_ethnicity[,(length(unique(patient_id))),
                                            by = ethnicity]
colnames(patient_by_ethnicity)[2] = 'n'
patient_by_ethnicity = patient_by_ethnicity[order(patient_by_ethnicity$n)]
patient_by_ethnicity$ethnicity = factor(patient_by_ethnicity$ethnicity,
                                       patient_by_ethnicity$ethnicity)

ggplot(data = patient_by_ethnicity, 
       aes(x = ethnicity, y = n, 
           fill = ethnicity, label = n)) + 
       geom_bar(stat = "identity") + 
       geom_text(vjust = -1, size = 3) +
       ylab('Number of patients') +
       ggtitle("patients' distribution across ethnicities") +
       theme_classic(base_size = 20) + 
       theme(axis.text.x = element_text(angle = 45, 
                                        hjust = 1))
```

<img src="https://github.com/McGranahanLab/LCCE_workshop_2023/blob/master/support_illustrations/R/output_22_0.png" data-canonical-src="https://github.com/McGranahanLab/LCCE_workshop_2023/blob/master/support_illustrations/R/output_22_0.png" width="400" height="400" />


```R
ggplot(data = clinical_df, aes(x = packyears)) + 
       geom_histogram(binwidth = 5) + 
       xlab('Pack years') +  ylab('Number of patients') +
       ggtitle("Pack years") +
       theme_classic(base_size = 20)
```

<img src="https://github.com/McGranahanLab/LCCE_workshop_2023/blob/master/support_illustrations/R/output_23_0.png" data-canonical-src="https://github.com/McGranahanLab/LCCE_workshop_2023/blob/master/support_illustrations/R/output_23_0.png" width="400" height="400" />
   
```R
ggplot(data = clinical_df, aes(x = cigs_perday)) + 
       geom_histogram(binwidth = 5) + 
       xlab('Number of cigarettes per day') + 
       ylab('Number of patients') +
       ggtitle("Number of cigarettes per day") +
       theme_classic(base_size = 20)
```

<img src="https://github.com/McGranahanLab/LCCE_workshop_2023/blob/master/support_illustrations/R/output_24_0.png" data-canonical-src="https://github.com/McGranahanLab/LCCE_workshop_2023/blob/master/support_illustrations/R/output_24_0.png" width="400" height="400" />

--------------------------------------------------------------------------------
# Pathology data

TRACERx cohort consists of 421 patients, harbouring 432 genomically independent tumours. Each line in this data frame corresponds to one of these tumours, reporting clinical data and histological features.

## Reading data into R


```R
tumor_df = readRDS('figurecode/data/20221109_TRACERx421_all_tumour_df.rds')
# rename columns to match ones in mutation table and cna
# please do not skip this step
colnames(tumor_df) = gsub('tumour_id_muttable_cruk', 'tumour_id',
                          colnames(tumor_df))
colnames(tumor_df) = gsub('cruk_id', 'patient_id', colnames(tumor_df))
```

## Column description 


```R
head(tumor_df)
```

<table class="dataframe"> 
<thead>
	<tr><th scope=col>tumour_id</th><th scope=col>patient_id</th><th scope=col>clinical_sex</th><th scope=col>age</th><th scope=col>ethnicity</th><th scope=col>Histology_per_tumour_id_muttable</th><th scope=col>histology_3</th><th scope=col>LUAD_pred_subtype_with.IMA_per_tumour</th><th scope=col>site_per_lesion</th><th scope=col>pT_stage_per_lesion</th><th scope=col>pN_stage_per_lesion</th><th scope=col>size_pathology_per_lesion</th><th scope=col>vascular_invasion_per_lesion</th><th scope=col>pleural_invasion_per_lesion</th><th scope=col>smoking_status_merged</th><th scope=col>cigs_perday</th><th scope=col>years_smoking</th><th scope=col>pack_years</th><th scope=col>is.family.lung</th><th scope=col>pathologyTNM</th></tr>
</thead>
<tbody>
	<tr><td>CRUK0034</td><td>CRUK0034</td><td>Female</td><td>68</td><td>White- Irish  </td><td>Invasive adenocarcinoma</td><td>LUAD </td><td>acinar   </td><td>Right Upper Lobe</td><td>2a</td><td>0</td><td>40</td><td>Yes</td><td>No </td><td>Ex-Smoker</td><td>20.0</td><td>35</td><td> 35.000</td><td> TRUE</td><td>IB </td></tr>
	<tr><td>CRUK0150</td><td>CRUK0150</td><td>Male  </td><td>81</td><td>White- British</td><td>LCNEC                  </td><td>Other</td><td>NA       </td><td>Left Upper Lobe </td><td>3 </td><td>0</td><td>75</td><td>Yes</td><td>No </td><td>Ex-Smoker</td><td>44.5</td><td>49</td><td>109.025</td><td>FALSE</td><td>IIB</td></tr>
	<tr><td>CRUK0159</td><td>CRUK0159</td><td>Male  </td><td>60</td><td>White- British</td><td>Invasive adenocarcinoma</td><td>LUAD </td><td>acinar   </td><td>Right Upper Lobe</td><td>2a</td><td>0</td><td>36</td><td>Yes</td><td>Yes</td><td>Smoker   </td><td>20.0</td><td>38</td><td> 38.000</td><td>FALSE</td><td>IB </td></tr>
	<tr><td>CRUK0090</td><td>CRUK0090</td><td>Male  </td><td>65</td><td>White- British</td><td>Squamous cell carcinoma</td><td>LUSC </td><td>NA       </td><td>Right Upper Lobe</td><td>2a</td><td>1</td><td>35</td><td>Yes</td><td>Yes</td><td>Ex-Smoker</td><td>10.0</td><td>35</td><td> 17.500</td><td>FALSE</td><td>IIA</td></tr>
	<tr><td>CRUK0045</td><td>CRUK0045</td><td>Male  </td><td>85</td><td>White- British</td><td>Invasive adenocarcinoma</td><td>LUAD </td><td>papillary</td><td>Left Lower Lobe </td><td>2a</td><td>0</td><td>48</td><td>Yes</td><td>Yes</td><td>Ex-Smoker</td><td>10.0</td><td>25</td><td> 12.500</td><td>FALSE</td><td>IB </td></tr>
	<tr><td>CRUK0076</td><td>CRUK0076</td><td>Male  </td><td>63</td><td>White- British</td><td>Squamous cell carcinoma</td><td>LUSC </td><td>NA       </td><td>Right Lower Lobe</td><td>2a</td><td>0</td><td>32</td><td>No </td><td>No </td><td>Smoker   </td><td>40.0</td><td>51</td><td>102.000</td><td>FALSE</td><td>IB </td></tr>
</tbody>
</table>

The columns in the dataframe are the following:
* `patient_id` : unique patient identifier
* `tumour_id` : unique tumor identifier
* `clinical_sex`: patient sex
* `age` : patient age
* `ethnicity` : patient ethnicity. It is one of: `White- Irish`, `White- British`, `Caribbean`, `Black`, `White and Asian`, `White-European`, `White- Other`, `South American`, `Indian`, `Middle eastern`, `White and Black`)
* `Histology_per_tumour_id_muttable` : full name of the tumor sample histological subtype. It's one of: `Invasive adenocarcinoma`, `LCNEC`, `Squamous cell carcinoma`, `Pleomorphic Adenosquamous carcinoma`, `Carcinosarcoma`, `combined LUAD and LCNEC`, `Large cell carcinoma`, `Collision LUAD and LUSC`.
* `histology_3` : for samples that are either `Invasive adenocarcinoma` or `Squamous cell carcinoma` this column is equal to LUAD and LUSC respectively. For all other histologies, this column contains `Other`.
* `LUAD_pred_subtype_with.IMA_per_tumour` : For LUAD samples, this column contains the tissue architecture growth pattern. Such patterns are inferred from diagnostic H&E slides, and they can be divided in two categories: low-grade (lepidic, mid grade, papillary and acinar) and high-grade (cribriform, micropapillary and solid).
* `site_per_lesion` : location of the tumor. It is one of `Right Upper Lobe`, `Left Upper Lobe`, `Left Lower Lobe`, `Right Lower Lobe`, `Right Middle Lobe`, `Left Upper lobe`
* `pT_stage_per_lesion` : tumor stage, please see [CRUK TNM staging page](https://www.cancerresearchuk.org/about-cancer/lung-cancer/stages-types-grades/tnm-staging) for the detailed description
* `pN_stage_per_lesion` : lymph node stage, please see [CRUK TNM staging page](https://www.cancerresearchuk.org/about-cancer/lung-cancer/stages-types-grades/tnm-staging) for the detailed description
* `size_pathology_per_lesion` : pathological tumor size
* `vascular_invasion_per_lesion` : logical indicating the presence of lymphovascular invasion.
* `pleural_invasion_per_lesion` : logical indicating the presence of visceral pleural invasion.
* `smoking_status_merged` : smoking status of the patient. Can be `Ex-Smoker`, `Smoker` and `Never Smoked`
* `cigs_perday` : number of cigarettes smoked per day. There are non integer values because some patients smoke cigars or pipes, whose amount was converted to the equivalent in cigarette counts. One cigar is assumed to be equivalent to approximately 1.5 cigarettes, and for pipes, one bowl of tobacco is equivalent to 2.5 cigarettes, following the table presented [here](http://www.smoking2.nes.scot.nhs.uk/module4/working-out-cigarette-equivalents.html) for conversions.
* `years_smoking` : duration for smoking in terms of years.
* `pack_years` : number of cigarette packs smoked per year.
* `is.family.lung` : logical indicating whether there is a history of lung cancer in the family.
* `pathologyTNM` : tumor stage identified from pathology report. One of `IA`, `IB`, `IIA`, `IIB`, `IIIA`, `IIIB`. Please see [here](https://www.cancerresearchuk.org/about-cancer/lung-cancer/stages-types-grades/tnm-staging) for more details.

##  Overview plots 
Let's have a look at patients' distribution across tumor subtypes


```R
patient_by_subtype = as.data.table(tumor_df)
patient_by_subtype = patient_by_subtype[,(length(unique(tumour_id))),
                                        by = Histology_per_tumour_id_muttable]
colnames(patient_by_subtype) = c('subtype', 'n')
patient_by_subtype = patient_by_subtype[order(patient_by_subtype$n)]
patient_by_subtype$subtype = factor(patient_by_subtype$subtype,
                                    patient_by_subtype$subtype)

ggplot(data = patient_by_subtype, 
       aes(x = subtype, y = n, fill = subtype, label = n)) +
       geom_bar(stat = "identity") + 
       geom_text(vjust = -1, size = 3) +
       xlab('Histological subtype') + ylab('Number of tumors') +
       theme_classic(base_size = 20) + 
       theme(axis.text.x = element_text(angle = 45, 
                                        hjust = 1), 
             legend.position = 'none') 
```

<img src="https://github.com/McGranahanLab/LCCE_workshop_2023/blob/master/support_illustrations/R/output_32_0.png" data-canonical-src="https://github.com/McGranahanLab/LCCE_workshop_2023/blob/master/support_illustrations/R/output_32_0.png" width="400" height="400" />

--------------------------------------------------------------------------------
# Somatic mutation data

This table contains information about somatic mutations found across the cohort. Here mutations are reported on tumor level, i.e. even if a mutation appeared in just 1 tumor region in patient X, it will be linked in this table to patient X.  

## Reading data into R
The code below shows how to load mutational data in the memory of your computer.

```R
mut_table = read_fst('figurecode/data/20221109_TRACERx421_mutation_table.fst')

# simplify mutation_id, please do not skip this step
muts_to_simplify <- grepl(';', mut_table$mutation_id)
mut_table[muts_to_simplify, ]$mutation_id = sapply(mut_table[muts_to_simplify, ]$mutation_id,
                                                   function(x) sub(':', paste0('_', 
                                                                               gsub('.*;', '', x),
                                                                               ':'), x))
mut_table[muts_to_simplify, ]$mutation_id = gsub(';.*', '',
                                                 mut_table[muts_to_simplify, ]$mutation_id)

# modify exonic.func column for clarity, please do not skip this step
mut_table[grep('UNKNOWN', mut_table$exonic.func), ]$exonic.func <- 'unknown'
                                                   
# re-order columns for clarity, please do no skip this step
mut_table <- mut_table[, c('patient_id', 'tumour_id', 'mutation_id', 
                           'chr', 'start', 'stop', 'ref', 'var',
                           'Hugo_Symbol', 'func', 'exonic.func', 
                           'NucleotideChange', 'AAChange', 
                           'GL_VAF', 'GL_nAlt', 'GL_depth', 
                           'ITHState', 'PyCloneClonal_SC', 
                           'PyCloneCluster_SC', 'cleanCluster_SC',
                           'combTiming_SC', 'DriverMut')]
```

## Column description 

```R
head(mut_table)
```

<table class="dataframe"> 
<thead>
	<tr><th></th><th scope=col>patient_id</th><th scope=col>tumour_id</th><th scope=col>mutation_id</th><th scope=col>chr</th><th scope=col>start</th><th scope=col>stop</th><th scope=col>ref</th><th scope=col>var</th><th scope=col>Hugo_Symbol</th><th scope=col>func</th><th scope=col>⋯</th><th scope=col>AAChange</th><th scope=col>GL_VAF</th><th scope=col>GL_nAlt</th><th scope=col>GL_depth</th><th scope=col>ITHState</th><th scope=col>PyCloneClonal_SC</th><th scope=col>PyCloneCluster_SC</th><th scope=col>cleanCluster_SC</th><th scope=col>combTiming_SC</th><th scope=col>DriverMut</th></tr>
</thead>
<tbody>
	<tr><th scope=row>1</th><td>CRUK0005</td><td>CRUK0005</td><td>CRUK0005:19:34291428:G</td><td>chr19</td><td>34291428</td><td>34291428</td><td>G</td><td>T</td><td>KCTD15     </td><td>intronic      </td><td>⋯</td><td>NA      </td><td>0   </td><td>0</td><td>187</td><td>1</td><td>S</td><td>3</td><td>TRUE</td><td>subclonal</td><td>FALSE</td></tr>
	<tr><th scope=row>2</th><td>CRUK0005</td><td>CRUK0005</td><td>CRUK0005:19:9084770:C </td><td>chr19</td><td>9084770 </td><td>9084770 </td><td>C</td><td>A</td><td>MUC16      </td><td>exonic        </td><td>⋯</td><td>p.V2349L</td><td>0.39</td><td>2</td><td>510</td><td>1</td><td>C</td><td>2</td><td>TRUE</td><td>early    </td><td>FALSE</td></tr>
	<tr><th scope=row>3</th><td>CRUK0005</td><td>CRUK0005</td><td>CRUK0005:1:2160418:G  </td><td>chr1 </td><td>2160418 </td><td>2160418 </td><td>G</td><td>T</td><td>SKI        </td><td>exonic        </td><td>⋯</td><td>p.P71P  </td><td>0   </td><td>0</td><td>114</td><td>1</td><td>C</td><td>2</td><td>TRUE</td><td>early    </td><td>FALSE</td></tr>
	<tr><th scope=row>4</th><td>CRUK0005</td><td>CRUK0005</td><td>CRUK0005:19:40095981:G</td><td>chr19</td><td>40095981</td><td>40095981</td><td>G</td><td>T</td><td>LGALS13    </td><td>exonic        </td><td>⋯</td><td>p.G86C  </td><td>0   </td><td>0</td><td>659</td><td>1</td><td>C</td><td>2</td><td>TRUE</td><td>early    </td><td>FALSE</td></tr>
	<tr><th scope=row>5</th><td>CRUK0005</td><td>CRUK0005</td><td>CRUK0005:19:41313703:C</td><td>chr19</td><td>41313703</td><td>41313703</td><td>C</td><td>G</td><td>RAB4B-EGLN2</td><td>ncRNA_intronic</td><td>⋯</td><td>NA      </td><td>0   </td><td>0</td><td>894</td><td>3</td><td>S</td><td>5</td><td>TRUE</td><td>subclonal</td><td>FALSE</td></tr>
	<tr><th scope=row>6</th><td>CRUK0005</td><td>CRUK0005</td><td>CRUK0005:20:31387110:T</td><td>chr20</td><td>31387110</td><td>31387110</td><td>T</td><td>A</td><td>DNMT3B     </td><td>exonic        </td><td>⋯</td><td>p.S483T </td><td>0   </td><td>0</td><td>461</td><td>1</td><td>C</td><td>2</td><td>TRUE</td><td>early    </td><td>FALSE</td></tr>
</tbody>
</table>

* `patient_id` : unique patient identifier
* `tumour_id` : unique tumor identifier
> Please note that one patient can have 2 distinct genomic tumours. For example:


```R
unique(mut_table[mut_table$patient_id == 'CRUK0223', ]$tumour_id)
```
Will produce: `CRUK0223_Tumour1` and `CRUK0223_Tumour2`

* `mutation_id` : a unique identifier for detected somatic mutation. An identifier has the following format: tumour_id:chromosome:position:**reference** base pair.
* `chr` : chromosome where mutation is located
* `start` : start position of a mutation
* `stop` : end position of a mutation
> `start` and `stop` are matching for all mutations, even for deletions and insertions
* `ref` : reference nucleotide
* `var` : alternative nucleotide
* `Hugo_Symbol` : official gene symbol to which mutation belongs. In case mutation is located in the intergenic space( `fun` column is equal to `intergenic`, the name of the closest gene is given).
* `func` : location of a mutation in respect to a gene it was assigned to. One of:`exonic`, `splicing`, `exonic;splicing`, `UTR3`, `UTR5`, `UTR5;UTR3`, `intronic`, `upstream`, `downstream`,  `upstream;downstream`, `ncRNA_exonic`, `ncRNA_splicing`, `ncRNA_UTR5`, `ncRNA_UTR3`, `ncRNA_intronic` and `intergenic`.
* `exonic.func` : if a mutation is located in an exon, this column will indicate how it disrupts the protein. One of: `frameshift insertion`, `frameshift substitution`, `immediate-stopgain`, `nonframeshift insertion`, `nonframeshift substitution`, `nonsynonymous`, `nonsynonymous SNV`, `stopgain SNV`, `stoploss SNV`, `synonymous`, `synonymous SNV`, `unknown` or `NA`. `synonymous` and `nonsynonymous` indicates that mutation is a multi-nucleotide variants (i.e. CC -> AG), yet it does not result into frameshift or amino acid change.
* `NucleotideChange` : string indicating nucleotide change in the coordinates of CDS. String format is presented in the following notation: c.`reference nucleotide``position in CDS``alternative nucleotide`.
* `AAChange` : string indicating amino acid change in the coordinates of protein. String format is presented in the following notation: p.`reference amino acid``position in protein``alternative amino acid`.
* `GL_VAF` : variant allele frequency (VAF) of a mutation in germline sample
* `GL_nAlt` : number of sequencing reads displaying alternative allele in germline sample
* `GL_depth` : total depth (number of sequencing reads) covering mutation in germline sample
* `ITHState` : intratumor heterogeneity state. One of `1`, `2` or `3`, where
* `PyCloneClonal_SC` : clonality status of a mutation: clonal (`C`) or subclonal(`S`)
* `PyCloneCluster_SC` : cluster id from pyclone to which mutation belongs
* `cleanCluster_SC` : cluster id from pyclone to which mutation belongs, inconsistent clusters were removed
* `combTiming_SC`  : timing then mutation has occurred. One of `subclonal`, `early` (mutation occurs early in tumor development), `late` (mutation occurs late in tumor development), `Unknown` or `NA`
* `DriverMut` : indicates, if mutation is a known driver mutation. Can be `FALSE` or `TRUE`

##  Overview plots

Let's have a look at the distribution of number of mutations per tumor (also known as mutation burden):

```R
n_muts_per_tumor = as.data.table(mut_table)
n_muts_per_tumor = n_muts_per_tumor[,.(length(unique(mutation_id))),
                                    by = tumour_id]
setnames(n_muts_per_tumor, 'V1', 'n_muts')

ggplot(n_muts_per_tumor, aes(x = n_muts)) + 
       geom_histogram(binwidth = 100, fill = 'black') + 
       xlab('Number of mutations') + 
       ylab('Number of tumors') + 
       theme_classic(base_size = 20)
```

<img src="https://github.com/McGranahanLab/LCCE_workshop_2023/blob/master/support_illustrations/R/output_43_0.png" data-canonical-src="https://github.com/McGranahanLab/LCCE_workshop_2023/blob/master/support_illustrations/R/output_43_0.png" width="400" height="400" />

Let's examine top 20 non-synonymously mutated genes:

```R
# select non-synonymously mutated genes
n_pats_per_gene = mut_table[mut_table$func %in% c('exonic', 'exonic;splicing'), ]
n_pats_per_gene = n_pats_per_gene[!n_pats_per_gene$exonic.func %in% 
                                   c('synonymous', 'synonymous SNV', 'unknown'), ] 
n_pats_per_gene = n_pats_per_gene[!is.na(n_pats_per_gene$exonic.func), ]

# compute number of patients in which each gene is mutated
n_pats_per_gene = as.data.table(n_pats_per_gene)
n_pats_per_gene = n_pats_per_gene[,.(length(unique(patient_id))), 
                                  by = Hugo_Symbol]
setnames(n_pats_per_gene, 'V1', 'N_patients')

# select top 20
n_pats_per_gene = n_pats_per_gene[order(-N_patients)]
n_pats_per_gene = n_pats_per_gene[1:20]
n_pats_per_gene[, Hugo_Symbol := factor(Hugo_Symbol,
                                        levels = Hugo_Symbol)]

# plot
ggplot(n_pats_per_gene,
       aes(x = Hugo_Symbol, y = N_patients, label = N_patients)) + 
       geom_bar(stat = 'identity', fill = 'black') + 
       geom_text(vjust = -1) +
       xlab('Gene') + ylab('Number of patients') + 
       theme_classic(base_size = 20) + 
       theme(axis.text.x = element_text(angle = 45, hjust = 1))
```

<img src="https://github.com/McGranahanLab/LCCE_workshop_2023/blob/master/support_illustrations/R/output_45_0.png" data-canonical-src="https://github.com/McGranahanLab/LCCE_workshop_2023/blob/master/support_illustrations/R/output_45_0.png" width="400" height="400" />

--------------------------------------------------------------------------------
# Somatic mutation data (per region)

The table loaded above in the [somatic mutation data](#Somatic-mutation-data) section describes mutations found in every tumor. However, due to tumor heterogeneity a more fine grained mutation data can be very useful. In this section a table containing somatic mutation data found in every section of a tumor is described. 

## Reading data into R
The code below shows how to load mutational data in the memory of your computer and to simplify some columns for your convinience. 
> **Please do use the snippet below to read your data in as we performed some modifications in order to streamline your future analysis**

```R
# read table into memory
mut_table_region = read_fst('figurecode/data/20221123_TRACERx421_mutation_table_region.fst')

# simplify RegionID, please do not skip this step
mut_table_region$is_lymphnode = grepl('LN', mut_table_region$RegionID)
mut_table_region$RegionID = gsub('.*[.]R|.*LN', '', mut_table_region$RegionID)
mut_table_region$RegionID = gsub('01', '1', mut_table_region$RegionID)
lymph_ids = mut_table_region$is_lymphnode == T
mut_table_region$RegionID[lymph_ids] = paste0('LN', mut_table_region$RegionID[lymph_ids])
tumor_ids = mut_table_region$is_lymphnode == F
mut_table_region$RegionID[tumor_ids] = paste0('R', mut_table_region$RegionID[tumor_ids])
mut_table_region$RegionID = apply(mut_table_region, 1, 
                                  function(x) paste0(x['tumour_id'], ':', 
                                                     x['RegionID']))
rm(tumor_ids, lymph_ids)
                           
# simplify mutation_id, please do not skip this step
muts_to_simplify <- grepl(';', mut_table_region$mutation_id)
mut_table_region[muts_to_simplify, ]$mutation_id = sapply(mut_table_region[muts_to_simplify, ]$mutation_id,
                                                          function(x) sub(':', 
                                                                          paste0('_', 
                                                                                 gsub('.*;', '', x),
                                                                                 ':'), x))
mut_table_region[muts_to_simplify, ]$mutation_id = gsub(';.*', '',
                                                        mut_table_region[muts_to_simplify, ]$mutation_id)

# simplify MajorCPN_SC and MinorCPN_SC, please do not skip this step
mut_table_region$r_id = gsub('.*:', '', mut_table_region$RegionID)
mut_table_region$r_id = paste0('.*', mut_table_region$r_id, ':')
mut_table_region$MajorCPN_SC = apply(mut_table_region, 1, 
                                     function(x) gsub(x['r_id'], '', x['MajorCPN_SC']))
mut_table_region$MajorCPN_SC = gsub(';.*', '', mut_table_region$MajorCPN_SC)
mut_table_region$MajorCPN_SC = suppressWarnings(as.integer(mut_table_region$MajorCPN_SC))
mut_table_region$MinorCPN_SC = apply(mut_table_region, 1, 
                                     function(x) gsub(x['r_id'], '', x['MinorCPN_SC']))
mut_table_region$MinorCPN_SC = gsub(';.*', '', mut_table_region$MinorCPN_SC)
mut_table_region$MinorCPN_SC = suppressWarnings(as.integer(mut_table_region$MinorCPN_SC))                                                 
                                                    
# re-order columns for clarity
mut_table_region = mut_table_region[, c('tumour_id', 'RegionID', 'is_lymphnode', 'mutation_id', 
                                        'var_count', 'depth', 'Is.present.region', 
                                        'CCF_pyclone_SC', 'CCF_phylo_SC', 'mut_cpn_SC', 
                                        'MajorCPN_SC', 'MinorCPN_SC', 'PyCloneCluster_SC',
                                        'PyCloneClonal_SC', 'cleanCluster_SC')]
```

## Column description

```R
head(mut_table_region)
```

<table class="dataframe"> 
<thead>
	<tr><th></th><th scope=col>tumour_id</th><th scope=col>RegionID</th><th scope=col>is_lymphnode</th><th scope=col>mutation_id</th><th scope=col>var_count</th><th scope=col>depth</th><th scope=col>Is.present.region</th><th scope=col>CCF_pyclone_SC</th><th scope=col>CCF_phylo_SC</th><th scope=col>mut_cpn_SC</th><th scope=col>MajorCPN_SC</th><th scope=col>MinorCPN_SC</th><th scope=col>PyCloneCluster_SC</th><th scope=col>PyCloneClonal_SC</th><th scope=col>cleanCluster_SC</th></tr>
</thead>
<tbody>
	<tr><th scope=row>1</th><td>CRUK0005</td><td>CRUK0005:R1</td><td>FALSE</td><td>CRUK0005:19:34291428:G</td><td>  5</td><td>159</td><td> TRUE</td><td>0.54</td><td>0.54</td><td>0.54</td><td>4</td><td>2</td><td>3</td><td>S</td><td>TRUE</td></tr>
	<tr><th scope=row>2</th><td>CRUK0005</td><td>CRUK0005:R1</td><td>FALSE</td><td>CRUK0005:19:9084770:C </td><td>149</td><td>498</td><td> TRUE</td><td>1.16</td><td>1.16</td><td>4.57</td><td>4</td><td>0</td><td>2</td><td>C</td><td>TRUE</td></tr>
	<tr><th scope=row>3</th><td>CRUK0005</td><td>CRUK0005:R1</td><td>FALSE</td><td>CRUK0005:1:2160418:G  </td><td> 27</td><td>171</td><td> TRUE</td><td>0.96</td><td>0.96</td><td>2.37</td><td>2</td><td>1</td><td>2</td><td>C</td><td>TRUE</td></tr>
	<tr><th scope=row>4</th><td>CRUK0005</td><td>CRUK0005:R1</td><td>FALSE</td><td>CRUK0005:19:40095981:G</td><td> 47</td><td>507</td><td> TRUE</td><td>1.21</td><td>1.21</td><td>1.25</td><td>2</td><td>0</td><td>2</td><td>C</td><td>TRUE</td></tr>
	<tr><th scope=row>5</th><td>CRUK0005</td><td>CRUK0005:R1</td><td>FALSE</td><td>CRUK0005:19:41313703:C</td><td>  0</td><td>616</td><td>FALSE</td><td>0.00</td><td>0.00</td><td>0.00</td><td>2</td><td>0</td><td>5</td><td>S</td><td>TRUE</td></tr>
	<tr><th scope=row>6</th><td>CRUK0005</td><td>CRUK0005:R1</td><td>FALSE</td><td>CRUK0005:20:31387110:T</td><td> 68</td><td>389</td><td> TRUE</td><td>0.92</td><td>0.92</td><td>2.76</td><td>3</td><td>1</td><td>2</td><td>C</td><td>TRUE</td></tr>
</tbody>
</table>


* `tumour_id` : unique tumor identifier
* `RegionID` : a unique identifier for a region inside the tumor. As it is a multiregional data, one tumor can have multiple `RegionID` linked to it. An identifier has the following format: tumour_id:region name. For example, CRUK0005:R1 is an identifier for the region 1 extracted from tumor CRUK0005 during the surgery. If region name starts with **"R"** it means that it was extracted from the actual tumor, and if it starts with **"LN"** the extraction was performed from the lymph node.
* `is_lymphnode` : boolean, indicating if extraction was performed from the actual tumor mass (FALSE) or from a lymph node (TRUE).
* `mutation_id` : a unique identifier for detected somatic mutation. An identifier has the following format: tumour_id:chromosome:position:**reference** base pair.
* `var_count` : number of reads covering that genomic position with the alternative base (mutated base pair) detected at the position.
* `depth` : total depth of sequencing (number of reads) at this position.
* `Is.present.region` : boolean indicator (TRUE/FALSE) of mutation's presence in this region of a tumor.
* `CCF_pyclone_SC` : cancer cell fraction (CCF) of a mutation derived from pyclone. CCF is a proportion of cancer cells that contain this mutation in the region, where 100 means that all cancer cells from the extracted region contain that mutation.
* `CCF_phylo_SC` : cancer cell fraction (CCF) of a mutation derived from a phylogenetic tree.
* `mut_cpn_SC ` : mutation copy number
* `MajorCPN_SC` : copy number of the major allele
* `MinorCPN_SC` : copy number of the minor allele
* `PyCloneCluster_SC` : cluster id from pyclone to which mutation belongs
* `PyCloneClonal_SC ` : clonality status of a mutation: clonal (C) or subclonal(S)
* `cleanCluster_SC` : cluster id from pyclone to which mutation belongs, inconsistent clusters were removed

## How to extract mutation coordinates
It may be useful for some of your analysis to have a separate data frame with the coordinates of all detected somatic mutations. The snippet below provides an example of how the coordinates can be derived from mutation ids.


```R
mutation_coords = strsplit(mut_table_region$mutation_id, ":")
mutation_coords = as.data.frame(do.call(rbind, mutation_coords))
colnames(mutation_coords) = c('tumour_id', 'chr', 'pos', 'REF')
mutation_coords$pos = as.numeric(mutation_coords$pos)
head(mutation_coords)
```

<table class="dataframe">
<thead>
	<tr><th></th><th scope=col>tumour_id</th><th scope=col>chr</th><th scope=col>pos</th><th scope=col>REF</th></tr>
</thead>
<tbody>
	<tr><th scope=row>1</th><td>CRUK0005</td><td>19</td><td>34291428</td><td>G</td></tr>
	<tr><th scope=row>2</th><td>CRUK0005</td><td>19</td><td> 9084770</td><td>C</td></tr>
	<tr><th scope=row>3</th><td>CRUK0005</td><td>1 </td><td> 2160418</td><td>G</td></tr>
	<tr><th scope=row>4</th><td>CRUK0005</td><td>19</td><td>40095981</td><td>G</td></tr>
	<tr><th scope=row>5</th><td>CRUK0005</td><td>19</td><td>41313703</td><td>C</td></tr>
	<tr><th scope=row>6</th><td>CRUK0005</td><td>20</td><td>31387110</td><td>T</td></tr>
</tbody>
</table>

##  Overview plots

Let's have a quick look at the distribution of number of regions per tumor:

```R
n_regions_per_tumor = as.data.table(mut_table_region)
n_regions_per_tumor = n_regions_per_tumor[,.(length(unique(RegionID))),
                                          by = tumour_id]
setnames(n_regions_per_tumor, 'V1', 'n_regions')

ggplot(n_regions_per_tumor, aes(x = n_regions)) + 
       geom_histogram(binwidth = 1, fill = 'black') + 
       xlab('Number of regions') + 
       ylab('Number of tumors') + 
       scale_x_continuous(breaks = seq(1, 12)) +
       theme_classic(base_size = 20)
```

<img src="https://github.com/McGranahanLab/LCCE_workshop_2023/blob/master/support_illustrations/R/output_56_0.png" data-canonical-src="https://github.com/McGranahanLab/LCCE_workshop_2023/blob/master/support_illustrations/R/output_56_0.png" width="400" height="400" />

Let's find and display overlaps of mutations between regions of `CRUK0005` tumor:

```R
cruk0005_mutations = mut_table_region[mut_table_region$tumour_id == 'CRUK0005', ]
cruk0005_mutations = cruk0005_mutations[cruk0005_mutations$Is.present.region == T, ]
cruk0005_mutations = cruk0005_mutations[, c('RegionID', 'mutation_id')]
regions <- unique(cruk0005_mutations$RegionID)
cruk0005_mutations = lapply(regions,
                            function(x) cruk0005_mutations[cruk0005_mutations$RegionID == x, ]$mutation_id)
names(cruk0005_mutations) <- gsub('.*:', '', regions)
ggvenn(cruk0005_mutations)           
```

<img src="https://github.com/McGranahanLab/LCCE_workshop_2023/blob/master/support_illustrations/R/output_58_0.png" data-canonical-src="https://github.com/McGranahanLab/LCCE_workshop_2023/blob/master/support_illustrations/R/output_58_0.png" width="400" height="400" />

--------------------------------------------------------------------------------

# Somatic copy number alterations (SCNA)
Out of all 1644 tumor regions, there were only 401 tumors for which it was possible to reconstruct phylogenetic trees (only tumors where the purity was sufficient to determine copy number states in at least two regions were retained), for a total of 1428 regions. This table contains the information about SCNA detected in each tumor sample corresponding to a specific region, inferred from *WES* data. 

## Reading data into R

```R
cna_table = read_fst('figurecode/data/20221109_TRACERx421_scna_table.fst')
# rename column sample to RegionID
colnames(cna_table) = gsub('^sample$', 'RegionID', colnames(cna_table))
# bring RegionID format to the one used in mutation table
# Please do not skip this step
cna_table$RegionID = gsub('_.*-', ':', cna_table$RegionID)
cna_table$RegionID = gsub('_SU_LN', ':LN', cna_table$RegionID)
cna_table$RegionID = gsub('LN01', 'LN1', cna_table$RegionID)
special_id = grepl('_', cna_table$tumour_id)
cna_table[special_id, ]$RegionID = gsub('.*:', ':', 
                                        cna_table[special_id, ]$RegionID)
```

## Column description

```R
head(cna_table)
```

<table class="dataframe">
<thead>
	<tr><th></th><th scope=col>patient_id</th><th scope=col>tumour_id</th><th scope=col>RegionID</th><th scope=col>chr</th><th scope=col>startpos</th><th scope=col>endpos</th><th scope=col>n.het</th><th scope=col>cnTotal</th><th scope=col>nMajor</th><th scope=col>nMinor</th><th scope=col>Ploidy</th><th scope=col>ACF</th><th scope=col>nAraw</th><th scope=col>nBraw</th><th scope=col>cpn_event_vs_ploidy</th><th scope=col>MSAI</th><th scope=col>samp_used_to_phase</th></tr>
	</thead>
<tbody>
	<tr><th scope=row>1</th><td>CRUK0005</td><td>CRUK0005</td><td>CRUK0005:R1</td><td>1</td><td>  762273</td><td> 2252860</td><td> 73</td><td>3</td><td>2</td><td>1</td><td>3.131282</td><td>0.15</td><td>2.463756</td><td>1.1847605</td><td>neutral</td><td>FALSE</td><td>CRUK0005_SU_T1-R2               </td></tr>
	<tr><th scope=row>2</th><td>CRUK0005</td><td>CRUK0005</td><td>CRUK0005:R1</td><td>1</td><td> 2252970</td><td> 2527412</td><td> 26</td><td>2</td><td>2</td><td>0</td><td>3.131282</td><td>0.15</td><td>1.645818</td><td>0.2840012</td><td>neutral</td><td>FALSE</td><td>CRUK0005_SU_T1-R2               </td></tr>
	<tr><th scope=row>3</th><td>CRUK0005</td><td>CRUK0005</td><td>CRUK0005:R1</td><td>1</td><td> 2527437</td><td> 2700215</td><td> 12</td><td>3</td><td>2</td><td>1</td><td>3.131282</td><td>0.15</td><td>2.187291</td><td>0.9560660</td><td>neutral</td><td>FALSE</td><td>CRUK0005_SU_T1-R3               </td></tr>
	<tr><th scope=row>4</th><td>CRUK0005</td><td>CRUK0005</td><td>CRUK0005:R1</td><td>1</td><td> 2700332</td><td>28531815</td><td>600</td><td>3</td><td>2</td><td>1</td><td>3.131282</td><td>0.15</td><td>1.725844</td><td>0.7082896</td><td>neutral</td><td>FALSE</td><td>CRUK0005_SU_T1-R2               </td></tr>
	<tr><th scope=row>5</th><td>CRUK0005</td><td>CRUK0005</td><td>CRUK0005:R1</td><td>1</td><td>28534782</td><td>29649999</td><td> 11</td><td>3</td><td>2</td><td>1</td><td>3.131282</td><td>0.15</td><td>1.711109</td><td>0.6956101</td><td>neutral</td><td>FALSE</td><td>CRUK0005_SU_T1-R2               </td></tr>
	<tr><th scope=row>6</th><td>CRUK0005</td><td>CRUK0005</td><td>CRUK0005:R1</td><td>1</td><td>29696060</td><td>35442691</td><td> 61</td><td>3</td><td>2</td><td>1</td><td>3.131282</td><td>0.15</td><td>1.534577</td><td>1.4659538</td><td>neutral</td><td>   NA</td><td>none_no_allelic_imbalance_called</td></tr>
</tbody>
</table>


The columns are the following:
* `patient_id` : unique patient identifier
* `tumour_id` : unique tumor identifier
> Please note that one patient can have 2 distinct genomic tumours. For example:

```R
unique(cna_table[cna_table$patient_id == 'CRUK0223', ]$tumour_id)
```
Will give `CRUK0223_Tumour1` and `CRUK0223_Tumour2`

* `RegionID` : a unique identifier for a region inside the tumor. As it is a multiregional data, one tumor can have multiple `RegionID` linked to it. An identifier has the following format: tumour_id:region name. For example, CRUK0005:R1 is an identifier for the region 1 extracted from tumor CRUK0005 during the surgery. If region name starts with **"R"** it means that it was extracted from the actual tumor, and if it starts with **"LN"** the extraction was performed from the lymph node.
* `chr` - `startpos` - `endpos`: coordinates of the copy number segment: chromosome - start position - end position
* `n.het` : number of heterozygous SNPs called on the segment.
* `cnTotal` : segment total copy number (ASCAT)
* `nMajor` : copy number of the major allele (ASCAT)
* `nMinor` : copy number of the minor allele (ASCAT)
* `Ploidy` : ploidy value of the sample (ASCAT) 
* `ACF` : Aberrant Cell Fraction (fraction of tumor cells in the sample) (ASCAT)
* `nAraw` : raw Allele specific copy number for the A-allele (ASCAT)
* `nBraw` : raw Allele specific copy number for the B-allele (ASCAT)
* `cpn_event_vs_ploidy` : copy number status with respect to the sample ploidy. It is a string whose value can be one of `c('neutral', 'gain', 'amp', 'loss', 'deep_loss')` E.g., if ploidy is 3 and cnTotal is 3, `cpn_event_vs_ploidy` will be `'neutral'`. If ploidy is 3 and cnTotal is 4, then `cpn_event_vs_ploidy` will be `'gain'`.
* `MSAI` : Mirrored Subclonal Allelic Imbalance. Logical indicating whether the corresponding allele specific copy number event corresponds to a mirrored subclonal allelic imbalance.
* `samp_used_to_phase` : ID of the sample whose allelic imbalance data was used to phase SNPs and estimate haplotype specific copy number profiles.

--------------------------------------------------------------------------------

# Counts for mutational signatures 

Somatic mutations observed in tumours are mainly caused by background mutational processes active in the tumour. The processes can be both of endogenous, i.e. DNA replication errors, or exogenous nature, i.e. exposure to carcinogens, such as tobacco smoke or asbestos. Each such mutational process causes a unique combination of mutations in specific trinucleotide contexts called mutational signatures. In the TRACERx study [deconstructSigs](https://github.com/raerose01/deconstructSigs) was used in order to identify each known mutational signatures' contribution to the somatic mutation profile of a tumor and/or region. All 432 tumors and 1553 out of 1644 tumor regions were subjected to this analysis. 

## Reading data into R 

```R
signature_counts = readRDS('figurecode/data/20221110_TRACERx421_mutationSignature_counts.rds')

# bring RegionID format to the one used in mutation table
# Please do not skip this step
c_perRegion <- signature_counts[['signature_counts_perRegion']]
c_perRegion <- as.data.table(c_perRegion)

c_perRegion[, tumour_id := gsub(":.*", "", RegionID)]
special_id = !c_perRegion$tumour_id %in% signature_counts[['signature_counts_perTumour']]$tumour_id
c_perRegion$tumour_id[special_id] = gsub(":.*T", "_Tumour", 
                                         c_perRegion$RegionID[special_id])
c_perRegion$tumour_id[special_id] = gsub(":SU_LN", "_Tumour", 
                                         c_perRegion$tumour_id[special_id])
c_perRegion$tumour_id[special_id] = gsub("[.].*", "", 
                                         c_perRegion$tumour_id[special_id])
c_perRegion[, RegionID := gsub('.*[.]|.*_', '', RegionID)]
c_perRegion[, RegionID := gsub('01', '1', RegionID)]
c_perRegion[grepl('CRUK0223', tumour_id)]$tumour_id = gsub('1$', '1a', 
                                                            c_perRegion[grepl('CRUK0223',
                                                                              tumour_id)]$tumour_id)
c_perRegion[grepl('CRUK0223', tumour_id)]$tumour_id = gsub('2$', '1', 
                                                            c_perRegion[grepl('CRUK0223',
                                                                              tumour_id)]$tumour_id)
c_perRegion[grepl('CRUK0223', tumour_id)]$tumour_id = gsub('1a$', '2', 
                                                            c_perRegion[grepl('CRUK0223',
                                                                              tumour_id)]$tumour_id)
c_perRegion[tumour_id == 'CRUK0721_Tumour1' & 
            RegionID %in% c('R2', 'R3', 'R4')]$tumour_id = 'CRUK0721_Tumour2'
c_perRegion[tumour_id == 'CRUK0620_Tumour2' & 
            RegionID %in% c('R1')]$tumour_id = 'CRUK0620_Tumour1'
c_perRegion[tumour_id == 'CRUK0301_Tumour1' & 
            RegionID %in% c('R3', 'R4')]$tumour_id = 'CRUK0301_Tumour2'
c_perRegion[tumour_id == 'CRUK0704_Tumour1' & 
            RegionID %in% c('R3', 'R4', 'R5')]$tumour_id = 'CRUK0704_Tumour3'
c_perRegion[tumour_id == 'CRUK0555_Tumour1' & 
            RegionID %in% c('R1', 'R2')]$tumour_id = 'CRUK0555_Tumour2'
c_perRegion[, RegionID := apply(c_perRegion, 1,
                                function(x) paste0(x['tumour_id'], ':',
                                                   x['RegionID']))]
c_perRegion[, tumour_id := NULL]
signature_counts[['signature_counts_perRegion']] <- as.data.frame(c_perRegion) 
rm(c_perRegion)
                                
# bring RegionID format to the one used in mutation table
# Please do not skip this step
c_subcl_perRegion <- signature_counts[['signature_counts_subclonalMuts_perRegion']]
c_subcl_perRegion <- as.data.table(c_subcl_perRegion)

c_subcl_perRegion[, tumour_id := gsub(":.*", "", RegionID)]
special_id = !c_subcl_perRegion$tumour_id %in% signature_counts[['signature_counts_perTumour']]$tumour_id
c_subcl_perRegion$tumour_id[special_id] = gsub(":.*T", "_Tumour", 
                                         c_subcl_perRegion$RegionID[special_id])
c_subcl_perRegion$tumour_id[special_id] = gsub(":SU_LN", "_Tumour", 
                                         c_subcl_perRegion$tumour_id[special_id])
c_subcl_perRegion$tumour_id[special_id] = gsub("[.].*", "", 
                                         c_subcl_perRegion$tumour_id[special_id])
c_subcl_perRegion[, RegionID := gsub('.*[.]|.*_', '', RegionID)]
c_subcl_perRegion[, RegionID := gsub('01', '1', RegionID)]
c_subcl_perRegion[grepl('CRUK0223', tumour_id)]$tumour_id = gsub('1$', '1a', 
                                                            c_subcl_perRegion[grepl('CRUK0223',
                                                                              tumour_id)]$tumour_id)
c_subcl_perRegion[grepl('CRUK0223', tumour_id)]$tumour_id = gsub('2$', '1', 
                                                            c_subcl_perRegion[grepl('CRUK0223',
                                                                              tumour_id)]$tumour_id)
c_subcl_perRegion[grepl('CRUK0223', tumour_id)]$tumour_id = gsub('1a$', '2', 
                                                            c_subcl_perRegion[grepl('CRUK0223',
                                                                              tumour_id)]$tumour_id)
c_subcl_perRegion[tumour_id == 'CRUK0721_Tumour1' & 
            RegionID %in% c('R2', 'R3', 'R4')]$tumour_id = 'CRUK0721_Tumour2'
c_subcl_perRegion[tumour_id == 'CRUK0620_Tumour2' & 
            RegionID %in% c('R1')]$tumour_id = 'CRUK0620_Tumour1'
c_subcl_perRegion[tumour_id == 'CRUK0301_Tumour1' & 
            RegionID %in% c('R3', 'R4')]$tumour_id = 'CRUK0301_Tumour2'
c_subcl_perRegion[tumour_id == 'CRUK0704_Tumour1' & 
            RegionID %in% c('R3', 'R4', 'R5')]$tumour_id = 'CRUK0704_Tumour3'
c_subcl_perRegion[tumour_id == 'CRUK0555_Tumour1' & 
            RegionID %in% c('R1', 'R2')]$tumour_id = 'CRUK0555_Tumour2'
c_subcl_perRegion[, RegionID := apply(c_subcl_perRegion, 1,
                                function(x) paste0(x['tumour_id'], ':',
                                                   x['RegionID']))]
c_subcl_perRegion[, tumour_id := NULL]
c_subcl_perRegion <- c_subcl_perRegion[apply(c_subcl_perRegion, 1, 
                                             function(x) sum(!is.na(x)) > 1)]
signature_counts[['signature_counts_subclonalMuts_perRegion']] <- as.data.frame(c_subcl_perRegion) 
rm(c_subcl_perRegion)
```

Unlike previous files, this Rds contains several tables collated as a list and accessible as following:


```R
head(signature_counts[['signature_counts_clonalMuts_perTumour']])
```

<table class="dataframe">
<thead>
	<tr><th></th><th scope=col>tumour_id</th><th scope=col>SBS1</th><th scope=col>SBS2</th><th scope=col>SBS4</th><th scope=col>SBS5</th><th scope=col>SBS13</th><th scope=col>SBS92</th><th scope=col>SBS44</th></tr>
</thead>
<tbody>
	<tr><th scope=row>1</th><td>CRUK0005</td><td>0</td><td> 0</td><td>216</td><td>130</td><td>  0</td><td>  0</td><td>0</td></tr>
	<tr><th scope=row>2</th><td>CRUK0057</td><td>0</td><td> 0</td><td>656</td><td>313</td><td>  0</td><td>  0</td><td>0</td></tr>
	<tr><th scope=row>3</th><td>CRUK0039</td><td>0</td><td>99</td><td>395</td><td>316</td><td>123</td><td>  0</td><td>0</td></tr>
	<tr><th scope=row>4</th><td>CRUK0196</td><td>0</td><td> 0</td><td>263</td><td>178</td><td> 41</td><td>140</td><td>0</td></tr>
	<tr><th scope=row>5</th><td>CRUK0023</td><td>0</td><td> 0</td><td>108</td><td> 75</td><td>  0</td><td> 22</td><td>0</td></tr>
	<tr><th scope=row>6</th><td>CRUK0050</td><td>0</td><td> 0</td><td> 86</td><td> 24</td><td>  0</td><td> 60</td><td>0</td></tr>
</tbody>
</table>

## Column description

There are six tables in the file:

* `signature_counts_perTumour` - contains signatures' counts per `tumor_id`
* `signature_counts_perRegion` - contains signatures' counts per tumor region (`RegionID`)
* `signature_counts_clonalMuts_perTumour` - contains signatures' counts per tumor (`tumor_id`) computed based on clonal mutations only 
* `signature_counts_privateMuts_perTumour` - contains signatures' counts per tumor (`tumor_id`) computed based on mutations specific to this tumour 
* `signature_counts_subclonalMuts_perRegion` - contains signatures' counts per tumor region (`RegionID`) computed based on subclonal mutations only 
* `signature_counts_subclonalMuts_perTumour`  - contains signatures' counts per tumor (`tumor_id`) computed based on subclonal mutations only

All tables have the same structure described above:
* `tumour_id` or `RegionID` - a unique tumor identifier or unique identifier for a region inside the tumor respectively. As it is a multiregional data, one tumor can have multiple `RegionID` linked to it. An identifier has the following format: tumour_id:region name. For example, CRUK0005:R1 is an identifier for the region 1 extracted from tumor CRUK0005 during the surgery. If region name starts with **"R"** it means that it was extracted from the actual tumor, and if it starts with **"LN"** the extraction was performed from the lymph node.
* `SBS1` - number (counts) of the mutations observed in [SBS1 context (clock-like etiology)](https://cancer.sanger.ac.uk/signatures/sbs/sbs1/).
* `SBS2` - number (counts) of the mutations observed in [SBS2 context (APOBEC activity)](https://cancer.sanger.ac.uk/signatures/sbs/sbs2/).
* `SBS4` - number (counts) of the mutations observed in [SBS4 context (smoking)](https://cancer.sanger.ac.uk/signatures/sbs/sbs4/).
* `SBS5` - number (counts) of the mutations observed in [SBS5 context (unknown, smoking)](https://cancer.sanger.ac.uk/signatures/sbs/sbs5/).
* `SBS13` - number (counts) of the mutations observed in [SBS13 context (APOBEC activity)](https://cancer.sanger.ac.uk/signatures/sbs/sbs13/).
* `SBS17b` - number (counts) of the mutations observed in [SBS context (fluorouracil chemotherapy)](https://cancer.sanger.ac.uk/signatures/sbs/sbs17b/).
* `SBS92`	- number (counts) of the mutations observed in [SBS context (smoking)](https://cancer.sanger.ac.uk/signatures/sbs/sbs92/).
* `SBS44` - number (counts) of the mutations observed in [SBS context (defective DNA mismatch repair)](https://cancer.sanger.ac.uk/signatures/sbs/sbs44/).

--------------------------------------------------------------------------------
# Weights for mutational signatures

The data below show weight of each signature found in the sample. 

## Reading data into R

```R
signature_weights = readRDS('figurecode/data/20221110_TRACERx421_mutationSignature_weights.rds')

# bring RegionID format to the one used in mutation table
# Please do not skip this step
w_perRegion <- signature_weights[['signature_weights_perRegion']]
w_perRegion <- as.data.table(w_perRegion)

w_perRegion[, tumour_id := gsub(":.*", "", RegionID)]
special_id = !w_perRegion$tumour_id %in% signature_weights[['signature_weights_perTumour']]$tumour_id
w_perRegion$tumour_id[special_id] = gsub(":.*T", "_Tumour", 
                                         w_perRegion$RegionID[special_id])
w_perRegion$tumour_id[special_id] = gsub(":SU_LN", "_Tumour", 
                                         w_perRegion$tumour_id[special_id])
w_perRegion$tumour_id[special_id] = gsub("[.].*", "", 
                                         w_perRegion$tumour_id[special_id])
w_perRegion[, RegionID := gsub('.*[.]|.*_', '', RegionID)]
w_perRegion[, RegionID := gsub('01', '1', RegionID)]
w_perRegion[grepl('CRUK0223', tumour_id)]$tumour_id = gsub('1$', '1a', 
                                                            w_perRegion[grepl('CRUK0223',
                                                                              tumour_id)]$tumour_id)
w_perRegion[grepl('CRUK0223', tumour_id)]$tumour_id = gsub('2$', '1', 
                                                            w_perRegion[grepl('CRUK0223',
                                                                              tumour_id)]$tumour_id)
w_perRegion[grepl('CRUK0223', tumour_id)]$tumour_id = gsub('1a$', '2', 
                                                            w_perRegion[grepl('CRUK0223',
                                                                              tumour_id)]$tumour_id)
w_perRegion[tumour_id == 'CRUK0721_Tumour1' & 
            RegionID %in% c('R2', 'R3', 'R4')]$tumour_id = 'CRUK0721_Tumour2'
w_perRegion[tumour_id == 'CRUK0620_Tumour2' & 
            RegionID %in% c('R1')]$tumour_id = 'CRUK0620_Tumour1'
w_perRegion[tumour_id == 'CRUK0301_Tumour1' & 
            RegionID %in% c('R3', 'R4')]$tumour_id = 'CRUK0301_Tumour2'
w_perRegion[tumour_id == 'CRUK0704_Tumour1' & 
            RegionID %in% c('R3', 'R4', 'R5')]$tumour_id = 'CRUK0704_Tumour3'
w_perRegion[tumour_id == 'CRUK0555_Tumour1' & 
            RegionID %in% c('R1', 'R2')]$tumour_id = 'CRUK0555_Tumour2'
w_perRegion[, RegionID := apply(w_perRegion, 1,
                                function(x) paste0(x['tumour_id'], ':',
                                                   x['RegionID']))]
w_perRegion[, tumour_id := NULL]
signature_weights[['signature_weights_perRegion']] <- as.data.frame(w_perRegion) 
rm(w_perRegion)
                                
# bring RegionID format to the one used in mutation table
# Please do not skip this step
w_subcl_perRegion <- signature_weights[['signature_weights_subclonalMuts_perRegion']]
w_subcl_perRegion <- as.data.table(w_subcl_perRegion)

w_subcl_perRegion[, tumour_id := gsub(":.*", "", RegionID)]
special_id = !w_subcl_perRegion$tumour_id %in% signature_weights[['signature_weights_perTumour']]$tumour_id
w_subcl_perRegion$tumour_id[special_id] = gsub(":.*T", "_Tumour", 
                                         w_subcl_perRegion$RegionID[special_id])
w_subcl_perRegion$tumour_id[special_id] = gsub(":SU_LN", "_Tumour", 
                                         w_subcl_perRegion$tumour_id[special_id])
w_subcl_perRegion$tumour_id[special_id] = gsub("[.].*", "", 
                                         w_subcl_perRegion$tumour_id[special_id])
w_subcl_perRegion[, RegionID := gsub('.*[.]|.*_', '', RegionID)]
w_subcl_perRegion[, RegionID := gsub('01', '1', RegionID)]
w_subcl_perRegion[grepl('CRUK0223', tumour_id)]$tumour_id = gsub('1$', '1a', 
                                                            w_subcl_perRegion[grepl('CRUK0223',
                                                                              tumour_id)]$tumour_id)
w_subcl_perRegion[grepl('CRUK0223', tumour_id)]$tumour_id = gsub('2$', '1', 
                                                            w_subcl_perRegion[grepl('CRUK0223',
                                                                              tumour_id)]$tumour_id)
w_subcl_perRegion[grepl('CRUK0223', tumour_id)]$tumour_id = gsub('1a$', '2', 
                                                            w_subcl_perRegion[grepl('CRUK0223',
                                                                              tumour_id)]$tumour_id)
w_subcl_perRegion[tumour_id == 'CRUK0721_Tumour1' & 
            RegionID %in% c('R2', 'R3', 'R4')]$tumour_id = 'CRUK0721_Tumour2'
w_subcl_perRegion[tumour_id == 'CRUK0620_Tumour2' & 
            RegionID %in% c('R1')]$tumour_id = 'CRUK0620_Tumour1'
w_subcl_perRegion[tumour_id == 'CRUK0301_Tumour1' & 
            RegionID %in% c('R3', 'R4')]$tumour_id = 'CRUK0301_Tumour2'
w_subcl_perRegion[tumour_id == 'CRUK0704_Tumour1' & 
            RegionID %in% c('R3', 'R4', 'R5')]$tumour_id = 'CRUK0704_Tumour3'
w_subcl_perRegion[tumour_id == 'CRUK0555_Tumour1' & 
            RegionID %in% c('R1', 'R2')]$tumour_id = 'CRUK0555_Tumour2'
w_subcl_perRegion[, RegionID := apply(w_subcl_perRegion, 1,
                                function(x) paste0(x['tumour_id'], ':',
                                                   x['RegionID']))]
w_subcl_perRegion[, tumour_id := NULL]
w_subcl_perRegion <- w_subcl_perRegion[apply(w_subcl_perRegion, 1, 
                                             function(x) sum(!is.na(x)) > 1)]
signature_weights[['signature_weights_subclonalMuts_perRegion']] <- as.data.frame(w_subcl_perRegion) 
rm(w_subcl_perRegion)
```

## Column description

There are six tables in the file:

* `signature_weights_perTumour` - contains signatures' weights per `tumor_id`
* `signature_weights_perRegion` - contains signatures' weights per tumor region (`RegionID`)
* `signature_weights_clonalMuts_perTumour` - contains signatures' weights per tumor (`tumor_id`) computed based on clonal mutations only 
* `signature_weights_privateMuts_perTumour` - contains signatures' weights per tumor (`tumor_id`) computed based on mutations specific to this tumour 
* `signature_weights_subclonalMuts_perRegion` - contains signatures' weights per tumor region (`RegionID`) computed based on subclonal mutations only 
* `signature_weights_subclonalMuts_perTumour`  - contains signatures' weights per tumor (`tumor_id`) computed based on subclonal mutations only 


All tables have the same structure described above:
* `tumour_id` or `RegionID` - a unique tumor identifier or unique identifier for a region inside the tumor respectively. As it is a multiregional data, one tumor can have multiple `RegionID` linked to it. An identifier has the following format: tumour_id:region name. For example, CRUK0005:R1 is an identifier for the region 1 extracted from tumor CRUK0005 during the surgery. If region name starts with **"R"** it means that it was extracted from the actual tumor, and if it starts with **"LN"** the extraction was performed from the lymph node.
* `SBS1` - number (counts) of the mutations observed in [SBS1 context (clock-like etiology)](https://cancer.sanger.ac.uk/signatures/sbs/sbs1/).
* `SBS2` - number (counts) of the mutations observed in [SBS2 context (APOBEC activity)](https://cancer.sanger.ac.uk/signatures/sbs/sbs2/).
* `SBS4` - number (counts) of the mutations observed in [SBS4 context (smoking)](https://cancer.sanger.ac.uk/signatures/sbs/sbs4/).
* `SBS5` - number (counts) of the mutations observed in [SBS5 context (unknown, smoking)](https://cancer.sanger.ac.uk/signatures/sbs/sbs5/).
* `SBS13` - number (counts) of the mutations observed in [SBS13 context (APOBEC activity)](https://cancer.sanger.ac.uk/signatures/sbs/sbs13/).
* `SBS17b` - number (counts) of the mutations observed in [SBS context (fluorouracil chemotherapy)](https://cancer.sanger.ac.uk/signatures/sbs/sbs17b/).
* `SBS92`	- number (counts) of the mutations observed in [SBS context (smoking)](https://cancer.sanger.ac.uk/signatures/sbs/sbs92/).
* `SBS44` - number (counts) of the mutations observed in [SBS context (defective DNA mismatch repair)](https://cancer.sanger.ac.uk/signatures/sbs/sbs44/).

# Expression data

While mutation tables give an overview of genetic variation, expression data provide a look on phenotypic variation. Expression data is available for 900 tumor samples (regions) and 97 normal samples derived from 353 patients. As this number is smaller than the number of regions presented in the mutation table, not all regions from the mutation table will have matching RNA-seq. The expression counts were obtained via [RSEM](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/1471-2105-12-323) and the normalised with [DESeq2](https://bioconductor.org/packages/release/bioc/html/DESeq2.html) and variant stabilizing transformation (VST).

## Reading data into R

```R
expression_normalised = read_fst('transcriptomics_scripts_data_updated/20221014_transcriptomic_DATA/2022-10-18_vst_counts.fst')

# remove samples not used in the study, please do not skip this step
expression_normalised = expression_normalised[, grepl('SU|gene_id', 
                                                      colnames(expression_normalised))]

# simplify column names, please do not skip this step
simplified_colnames = data.frame(original = colnames(expression_normalised))
simplified_colnames$tumour_id = gsub('_.*', '', simplified_colnames$original)
simplified_colnames$is_lymphnode = grepl('LN', simplified_colnames$original)
simplified_colnames$is_normal = grepl('_N', simplified_colnames$original)
simplified_colnames$RegionID = gsub('.*[-]R|.*N', '', simplified_colnames$original)
simplified_colnames$RegionID = gsub('01', '1', simplified_colnames$RegionID)
lymph_ids = simplified_colnames$is_lymphnode == T
simplified_colnames$RegionID[lymph_ids] = paste0('LN', simplified_colnames$RegionID[lymph_ids])
norm_ids = simplified_colnames$is_normal == T
simplified_colnames$RegionID[norm_ids] = paste0('N', simplified_colnames$RegionID[norm_ids])
tumor_ids = simplified_colnames$is_lymphnode == F & simplified_colnames$is_normal == F
simplified_colnames$RegionID[tumor_ids] = paste0('R', simplified_colnames$RegionID[tumor_ids])
simplified_colnames$RegionID = apply(simplified_colnames, 1, 
                                     function(x) paste0(x['tumour_id'], ':', 
                                                        x['RegionID']))
multiple_tumors = simplified_colnames[grepl('T2', simplified_colnames$original), ]
multiple_tumors = multiple_tumors$tumour_id 
multiple_tumors_T1 = which(simplified_colnames$tumour_id %in% multiple_tumors &
                           grepl('T1', simplified_colnames$original))
simplified_colnames[multiple_tumors_T1, ]$RegionID = gsub(':', '_Tumour1:',
                                                           simplified_colnames[multiple_tumors_T1, ]$RegionID)
multiple_tumors_T2 = which(simplified_colnames$tumour_id %in% multiple_tumors &
                           grepl('T2', simplified_colnames$original))
simplified_colnames[multiple_tumors_T2, ]$RegionID = gsub(':', '_Tumour2:',
                                                          simplified_colnames[multiple_tumors_T2, ]$RegionID)
simplified_colnames$RegionID = gsub('CRUK0301', 'CRUK0301_Tumour2',
                                     simplified_colnames$RegionID)
simplified_colnames$RegionID = gsub('CRUK0372', 'CRUK0372_Tumour1',
                                     simplified_colnames$RegionID)
simplified_colnames$RegionID = gsub('LN0', 'LN', simplified_colnames$RegionID)                                     
                                     
simplified_colnames$RegionID = gsub('CRUK0223_Tumour1', 'CRUK0223_Tumour3',
                                    simplified_colnames$RegionID)
simplified_colnames$RegionID = gsub('CRUK0223_Tumour2', 'CRUK0223_Tumour1',
                                     simplified_colnames$RegionID)
simplified_colnames$RegionID = gsub('CRUK0223_Tumour3', 'CRUK0223_Tumour2',
                                     simplified_colnames$RegionID)                
simplified_colnames$RegionID = gsub('CRUK0555:LN1', 'CRUK0555_Tumour1:LN1',
                                     simplified_colnames$RegionID)
simplified_colnames$RegionID = gsub('CRUK0555:R2', 'CRUK0555_Tumour2:R2',
                                     simplified_colnames$RegionID)
simplified_colnames$RegionID = gsub('CRUK0704_Tumour1:R4', 'CRUK0704_Tumour3:R4',
                                     simplified_colnames$RegionID)
simplified_colnames$RegionID = gsub('CRUK0704_Tumour1:R5', 'CRUK0704_Tumour3:R5',
                                     simplified_colnames$RegionID)
simplified_colnames$RegionID = gsub('CRUK0721:R1', 'CRUK0721_Tumour1:R1',
                                     simplified_colnames$RegionID)
simplified_colnames$RegionID = gsub('CRUK0721:R2', 'CRUK0721_Tumour2:R2',
                                     simplified_colnames$RegionID)
simplified_colnames = simplified_colnames[grepl('[:]N', simplified_colnames$RegionID) |
                                          simplified_colnames$RegionID %in% unique(mut_table_region$RegionID), ] 
simplified_colnames = simplified_colnames[, c('original', 'RegionID')]
simplified_colnames = rbind(data.frame(original = 'gene_id', 
                                       RegionID = 'gene_id'),
                            simplified_colnames)
                                     
expression_normalised = expression_normalised[, simplified_colnames$original]
colnames(expression_normalised) = simplified_colnames$RegionID                               
```

## Column description

```R
head(expression_normalised)
```

<table class="dataframe">
<thead>
	<tr><th></th><th scope=col>gene_id</th><th scope=col>CRUK0001:R1</th><th scope=col>CRUK0001:R3</th><th scope=col>CRUK0003:N1</th><th scope=col>CRUK0003:R1</th><th scope=col>CRUK0003:R2</th><th scope=col>CRUK0003:R3</th><th scope=col>CRUK0003:R4</th><th scope=col>CRUK0003:R6</th><th scope=col>CRUK0004:N1</th><th scope=col>⋯</th><th scope=col>CRUK0810:R8</th><th scope=col>CRUK0817:R1</th><th scope=col>CRUK0817:R2</th><th scope=col>CRUK0817:R3</th><th scope=col>CRUK0817:R4</th><th scope=col>CRUK0861:R1</th><th scope=col>CRUK0861:R2</th><th scope=col>CRUK0872:R2</th><th scope=col>CRUK0872:R3</th><th scope=col>CRUK0893:R2</th></tr>
</thead>
<tbody>
	<tr><th scope=row>1</th><td>A1BG    </td><td> 6.300184</td><td> 6.162286</td><td> 6.856617</td><td> 5.958781</td><td> 6.357624</td><td> 6.821905</td><td> 5.902041</td><td> 6.401399</td><td> 6.432464</td><td>⋯</td><td> 7.834920</td><td> 7.465417</td><td> 8.034020</td><td> 8.785558</td><td> 7.053750</td><td> 5.417938</td><td> 5.156235</td><td> 6.854803</td><td> 7.461703</td><td> 7.713047</td></tr>
	<tr><th scope=row>2</th><td>A1BG-AS1</td><td> 7.299841</td><td> 6.776151</td><td> 7.279843</td><td> 5.725312</td><td> 6.628837</td><td> 6.500208</td><td> 6.530271</td><td> 6.766143</td><td> 6.658945</td><td>⋯</td><td> 7.129082</td><td> 7.345260</td><td> 6.228153</td><td> 7.489663</td><td> 6.868048</td><td> 5.379690</td><td> 4.908129</td><td> 8.152088</td><td> 7.981795</td><td> 7.574490</td></tr>
	<tr><th scope=row>3</th><td>A1CF    </td><td> 5.301922</td><td> 4.889601</td><td> 5.095236</td><td> 5.995519</td><td> 5.815590</td><td> 5.182863</td><td> 5.784206</td><td> 5.318932</td><td> 5.151936</td><td>⋯</td><td> 5.460921</td><td>12.506811</td><td>11.830910</td><td>12.260495</td><td>12.199272</td><td> 4.709863</td><td> 5.157511</td><td> 4.430448</td><td> 4.937201</td><td> 4.895586</td></tr>
	<tr><th scope=row>4</th><td>A2M     </td><td>15.720134</td><td>16.469908</td><td>16.638460</td><td>14.573329</td><td>13.801763</td><td>15.041881</td><td>15.030110</td><td>15.372627</td><td>17.019262</td><td>⋯</td><td>14.729034</td><td>16.455774</td><td>15.551857</td><td>16.364214</td><td>14.191571</td><td>11.119586</td><td>11.633414</td><td>12.830827</td><td>13.161700</td><td>14.686122</td></tr>
	<tr><th scope=row>5</th><td>A2M-AS1 </td><td> 7.445299</td><td> 7.508788</td><td> 8.440294</td><td> 7.400676</td><td> 7.310232</td><td> 7.244854</td><td> 7.354586</td><td> 7.915736</td><td> 7.640877</td><td>⋯</td><td> 8.192547</td><td> 6.552023</td><td> 7.264658</td><td> 6.549136</td><td> 6.698869</td><td> 5.675605</td><td> 5.442307</td><td> 7.161121</td><td> 6.606680</td><td> 6.467002</td></tr>
	<tr><th scope=row>6</th><td>A2ML1   </td><td> 5.764884</td><td> 7.378502</td><td> 5.076507</td><td> 4.430448</td><td> 4.989637</td><td> 4.811094</td><td> 4.776911</td><td> 4.430448</td><td> 4.430448</td><td>⋯</td><td> 5.923963</td><td> 5.489124</td><td> 5.642271</td><td> 5.328128</td><td> 4.430448</td><td> 8.752135</td><td> 9.536209</td><td>11.590327</td><td>11.121595</td><td> 5.379726</td></tr>
</tbody>
</table>

The table has following structure:

* Column `gene_id` contains gene name normalised RNA counts for which are presented in each row  
* Other columns denote the tumor region where the sample was taken from. Clinical and pathological information for the samples can be derived from [`clinical_df`](https://github.com/McGranahanLab/LCCE_workshop_2023/wiki/R:-data-description-&-management#clinical-data) and [`tumor_df`](https://github.com/McGranahanLab/LCCE_workshop_2023/wiki/R:-data-description-&-management#pathology-data) described above by using column name as `RegionID`. **Columns whose name contains ":N" correspond to normal samples.**

## Differential expression data

In order to help you uncover genes that play key roles in specific cancer related biological processes, a differentical expression analysis was performed. The three main condacted comparisons were:

* tumor versus normal - a comparison between all tumor samples and all normal samples, see `de_tumor_vs_normal` table below 
* smoking - a comparison between samples derived from patients with various smoking status. Foe example, all never smokers vs all smokers. See `de_smoking` table below.
* stages - a comparison between samples derived from patients with various cancer stages, i.e. stage IA vs stage IB. See `stages` table below.

### Reading data into R

All differential expression tables are read from the web and do not require download:

* tumor versus normal 

```R
de_tumor_vs_normal = read.csv('https://www.dropbox.com/s/tfqviec7nqus3eu/TRACERx_normal_vs_tumor_limma_voom_results.csv?dl=1')
```

* smoking

```R
de_smoking = read.csv('https://www.dropbox.com/s/krk3yiybv6pk7ve/TRACERx_smoking_limma_voom_results.csv?dl=1')
```

* stages

```R
stages = read.csv('https://www.dropbox.com/s/5pvhxgorwkhw3uo/TRACERx_stages_limma_voom_results.csv?dl=1')
```

### Column description <a class="anchor" id="Differential-expression-Columns"></a>
All three tables have the same columns outlined below

```R
head(de_tumor_vs_normal)
```

<table class="dataframe">
<thead>
	<tr><th></th><th scope=col>logFC</th><th scope=col>AveExpr</th><th scope=col>t</th><th scope=col>P.Value</th><th scope=col>adj.P.Val</th><th scope=col>B</th><th scope=col>coef</th><th scope=col>gene_id</th></tr>
</thead>
<tbody>
	<tr><th scope=row>1</th><td>-5.799081</td><td>-3.453974</td><td>-43.07512</td><td>5.180671e-152</td><td>8.988983e-148</td><td>333.9986</td><td>tumour - normal</td><td>LINC01996</td></tr>
	<tr><th scope=row>2</th><td>-6.446966</td><td> 4.177331</td><td>-42.56483</td><td>2.566683e-150</td><td>2.226726e-146</td><td>333.3336</td><td>tumour - normal</td><td>AGER     </td></tr>
	<tr><th scope=row>3</th><td>-3.657807</td><td> 4.323172</td><td>-41.12269</td><td>1.864523e-145</td><td>1.078378e-141</td><td>322.1384</td><td>tumour - normal</td><td>FHL1     </td></tr>
	<tr><th scope=row>4</th><td>-2.982085</td><td> 1.958839</td><td>-40.23915</td><td>2.001835e-142</td><td>8.545676e-139</td><td>315.1422</td><td>tumour - normal</td><td>ARHGAP6  </td></tr>
	<tr><th scope=row>5</th><td>-3.962091</td><td> 4.472150</td><td>-40.21310</td><td>2.462589e-142</td><td>8.545676e-139</td><td>314.9550</td><td>tumour - normal</td><td>RTKN2    </td></tr>
	<tr><th scope=row>6</th><td>-3.155504</td><td> 2.834326</td><td>-39.47102</td><td>9.318918e-140</td><td>2.694876e-136</td><td>309.0471</td><td>tumour - normal</td><td>ADRB2    </td></tr>
</tbody>
</table>

Tables have following columns:

* `logFC`: log2 fold change of expression between conditions
* `AveExpr`: Average expression across all samples
* `t`: log2 fold change divided by its standard error
* `P.Value`: raw p-value (based on t) from test that log2 fold change differs from 0
* `adj.P.Val`: Benjamini-Hochberg false discovery rate adjusted p-value
* `B`: log-odds that gene is differentially expressed between conditions (less useful than the other columns)
* `coef` : comparison made
    * In `de_tumor_vs_normal` table this column takes a single value - `tumour - normal`.
    * In `de_smoking` table this columns has 3 distinct values, one of `Never.Smoked - Ex.Smoker`, `Smoker - Ex.Smoker`, `Smoker - Never.Smoked'
    * In `stages` table  this columns has 15 distinct values, one of `IB - IA`, `IIA - IA`, `IIB - IA`, `IIIA - IA`, `IIIB - IA`, `IIA - IB`, `IIB - IB`, `IIIA - IB`, `IIIB - IB`, `IIB - IIA`, `IIIA - IIA`, `IIIB - IIA`, `IIIA - IIB`, `IIIB - IIB`, `IIIB - IIIA`
* `gene_id` gene name

### Overview plots
Let's have a look at differential expression between tumor and normal samples. The plot below shows log2 fold change and adjusted p-values with down regulated genes marked in red and upregulated genes marked in green. Top 10 upregulated and downregulated genes (selected on base of log2FC) are labeled.

```R
de_tumor_vs_normal$de_status = 'not de'
de_tumor_vs_normal[de_tumor_vs_normal$logFC > 1 &
                   de_tumor_vs_normal$adj.P.Val < 0.05, ]$de_status = 'up-regulated'
de_tumor_vs_normal[de_tumor_vs_normal$logFC < -1 &
                   de_tumor_vs_normal$adj.P.Val < 0.05, ]$de_status = 'down-regulated'

# select top 10 
de_tumor_vs_normal = de_tumor_vs_normal[order(de_tumor_vs_normal$logFC,
                                              de_tumor_vs_normal$adj.P.Val), ]
de_tumor_vs_normal_top10 = rbind(head(de_tumor_vs_normal, 10),
                                 tail(de_tumor_vs_normal, 10))

ggplot(de_tumor_vs_normal, 
       aes(x = logFC, y = -log10(adj.P.Val), 
           color = de_status)) + 
    geom_point() +
    geom_label(data = de_tumor_vs_normal_top10, 
               mapping = aes(x = logFC, y = -log10(adj.P.Val),
                             color = de_status, label = gene_id)) +
    geom_vline(xintercept = -1) + geom_vline(xintercept = 1) + 
    scale_color_manual(values = c('red', 'black', 'green')) +
    xlim(c(-10, 10)) + 
    theme_classic(base_size = 20) + theme(legend.position = 'bottom')
```

<img src="https://github.com/McGranahanLab/LCCE_workshop_2023/blob/master/support_illustrations/R/output_92_0.png" data-canonical-src="https://github.com/McGranahanLab/LCCE_workshop_2023/blob/master/support_illustrations/R/output_92_0.png" width="400" height="400" />