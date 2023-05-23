# Required data
The R version of this notebook contains snipppets of code required to make some conversions that will make the columns present in different files compatible with one another. For the Python version we will read into memory the already **preprocessed** versions of all files, which can be found in the [GDrive](https://drive.google.com/drive/folders/1o5Qnh7av6QeC3h0_V_T_MufMl0L8nHNo?usp=share_link) of the workshop. We invite you to **download** the `LCCE_converted_data folder` of the gdrive, and unzip it in the same directory where this notebook is located, which is also where `figurecode` and `transcriptomics_scripts_data_updated` should have been downloaded following the instructions in the beginning of this tutorial. This procedure will produce the folder `LCCE_converted_data folder`, containing all the data required for this tutorial.


> Coordinates of mutations and CNAs in all listed files are in hg19.

--------------------------------------------------------------------------------
## Required software and packages 


In order to load the data into Python, perform minimal data wrangling and visualization, we reccomend using `pandas`, `pyreadr`, `matplotlib` and `seaborn` packages freely avaible from [`pip`](https://pypi.org/project/pip/) or [`conda`](https://docs.conda.io/en/latest/). But please do feel free to use any packages you are used to or find helpful!


```python
import collections
import pandas as pd
import pyreadr
import matplotlib.pyplot as plt
import seaborn as sns
from venn import venn
```

--------------------------------------------------------------------------------
# Clinical data

## Reading data into Python 
TRACERx cohort consists of 421 patients. Each line in this dataframe corresponds to one of these patients, reporting clinical data.


```python
clinical_df = pyreadr.read_r('figurecode/data/20221109_TRACERx421_all_patient_df.Rds')
clinical_df = pd.DataFrame(clinical_df[None])
```

## Column description


```python
clinical_df.head()
```
<div>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>cruk_id</th>
      <th>age</th>
      <th>sex</th>
      <th>ethnicity</th>
      <th>cigs_perday</th>
      <th>years_smoking</th>
      <th>packyears</th>
      <th>smoking_status_merged</th>
      <th>is.family.lung</th>
      <th>ECOG_PS</th>
      <th>...</th>
      <th>os_time</th>
      <th>cens_dfs</th>
      <th>dfs_time</th>
      <th>cens_dfs_any_event</th>
      <th>dfs_time_any_event</th>
      <th>cens_lung_event</th>
      <th>lung_event_time</th>
      <th>Relapse_cat</th>
      <th>Relapse_cat_new</th>
      <th>tx100</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>CRUK0034</td>
      <td>68</td>
      <td>Female</td>
      <td>White- Irish</td>
      <td>20.0</td>
      <td>35</td>
      <td>35.000</td>
      <td>Ex-Smoker</td>
      <td>True</td>
      <td>0.0</td>
      <td>...</td>
      <td>1849</td>
      <td>0</td>
      <td>1849</td>
      <td>0</td>
      <td>1849</td>
      <td>0</td>
      <td>1849</td>
      <td>NaN</td>
      <td>No rec</td>
      <td>True</td>
    </tr>
    <tr>
      <th>1</th>
      <td>CRUK0150</td>
      <td>81</td>
      <td>Male</td>
      <td>White- British</td>
      <td>44.5</td>
      <td>49</td>
      <td>109.025</td>
      <td>Ex-Smoker</td>
      <td>False</td>
      <td>0.0</td>
      <td>...</td>
      <td>1362</td>
      <td>1</td>
      <td>1362</td>
      <td>1</td>
      <td>1362</td>
      <td>0</td>
      <td>1362</td>
      <td>NaN</td>
      <td>No rec</td>
      <td>False</td>
    </tr>
    <tr>
      <th>2</th>
      <td>CRUK0159</td>
      <td>60</td>
      <td>Male</td>
      <td>White- British</td>
      <td>20.0</td>
      <td>38</td>
      <td>38.000</td>
      <td>Smoker</td>
      <td>False</td>
      <td>0.0</td>
      <td>...</td>
      <td>2224</td>
      <td>1</td>
      <td>2224</td>
      <td>1</td>
      <td>1935</td>
      <td>0</td>
      <td>2224</td>
      <td>Second primary lung</td>
      <td>No rec</td>
      <td>False</td>
    </tr>
    <tr>
      <th>3</th>
      <td>CRUK0090</td>
      <td>65</td>
      <td>Male</td>
      <td>White- British</td>
      <td>10.0</td>
      <td>35</td>
      <td>17.500</td>
      <td>Ex-Smoker</td>
      <td>False</td>
      <td>1.0</td>
      <td>...</td>
      <td>2365</td>
      <td>1</td>
      <td>1143</td>
      <td>1</td>
      <td>1143</td>
      <td>1</td>
      <td>1143</td>
      <td>Intrathoracic</td>
      <td>Intrathoracic</td>
      <td>True</td>
    </tr>
    <tr>
      <th>4</th>
      <td>CRUK0045</td>
      <td>85</td>
      <td>Male</td>
      <td>White- British</td>
      <td>10.0</td>
      <td>25</td>
      <td>12.500</td>
      <td>Ex-Smoker</td>
      <td>False</td>
      <td>1.0</td>
      <td>...</td>
      <td>986</td>
      <td>1</td>
      <td>917</td>
      <td>1</td>
      <td>917</td>
      <td>1</td>
      <td>917</td>
      <td>Intrathoracic</td>
      <td>Intrathoracic</td>
      <td>True</td>
    </tr>
  </tbody>
</table>
<p>5 rows × 45 columns</p>
</div>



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


```python
plt.figure(figsize = (8, 6))
plt.rcParams['font.size'] = '14'

sns.histplot(clinical_df['age'], binwidth=1, color = 'black', linewidth=0)
plt.ylabel('Number of patients')
plt.xlabel('Age')
plt.title('Patients distribution across age')
plt.show()
```

<img src="https://github.com/McGranahanLab/LCCE_workshop_2023/blob/master/support_illustrations/python/columns_description_in_python_15_0.png" data-canonical-src="https://github.com/McGranahanLab/LCCE_workshop_2023/blob/master/support_illustrations/python/columns_description_in_python_15_0.png" width="400" height="400" />


```python
# prepare data for plotting
n_patients_by_sex = clinical_df[['cruk_id', 'sex']]
n_patients_by_sex = n_patients_by_sex.groupby('sex').count()
n_patients_by_sex = n_patients_by_sex.reset_index()

plt.figure(figsize=(4, 6))
plt.rcParams['font.size'] = '14'

n_patients_sex_plots = sns.barplot(x = "sex", y = "cruk_id", 
                                   data = n_patients_by_sex)
for bar in n_patients_sex_plots.patches:
    n_patients_sex_plots.annotate(format(bar.get_height(), '.2f'),
                                  (bar.get_x() + bar.get_width() / 2,
                                   bar.get_height()), ha='center', 
                                  va='center', size=8, xytext=(0, 8),
                                  textcoords='offset points')
plt.ylabel('Number of patients')
plt.xlabel('Sex')
plt.title('Patients distribution across sex')
plt.show() 
```

<img src="https://github.com/McGranahanLab/LCCE_workshop_2023/blob/master/support_illustrations/python/columns_description_in_python_16_0.png" data-canonical-src="https://github.com/McGranahanLab/LCCE_workshop_2023/blob/master/support_illustrations/python/columns_description_in_python_16_0.png" width="400" height="400" />
z

```python
# prepare data for plotting
n_patients_by_etn = clinical_df[['cruk_id', 'ethnicity']]
n_patients_by_etn = n_patients_by_etn.groupby('ethnicity').count()
n_patients_by_etn = n_patients_by_etn.reset_index()
n_patients_by_etn = n_patients_by_etn.sort_values('cruk_id')

plt.figure(figsize=(8, 6))
# plt.rcParams['font.size'] = '14'

n_patients_etn_plots = sns.barplot(x = "ethnicity", y = "cruk_id", 
                                   data = n_patients_by_etn,
                                   order = n_patients_by_etn['ethnicity'])
for bar in n_patients_etn_plots.patches:
    n_patients_etn_plots.annotate(format(bar.get_height(), '.2f'),
                                  (bar.get_x() + bar.get_width() / 2,
                                   bar.get_height()), ha='center', 
                                  va='center', size=8, xytext=(0, 8),
                                  textcoords='offset points')
plt.ylabel('Number of patients')
plt.xlabel('Ethnicity')
plt.xticks(rotation = 45, ha = 'right')
plt.title('Patients distribution across ethnicity')
plt.show() 
```

<img src="https://github.com/McGranahanLab/LCCE_workshop_2023/blob/master/support_illustrations/python/columns_description_in_python_17_0.png" data-canonical-src="https://github.com/McGranahanLab/LCCE_workshop_2023/blob/master/support_illustrations/python/columns_description_in_python_17_0.png" width="400" height="450" />


```python
plt.figure(figsize = (8, 6))
# plt.rcParams['font.size'] = '14'

# plt.hist(clinical_df['packyears'], bins = 90, color = 'black')
sns.histplot(clinical_df['packyears'], binwidth = 5, color = 'black', linewidth=0)
plt.ylabel('Number of patients')
plt.xlabel('Pack years')
plt.title('Pack years')
plt.show() 
```

<img src="https://github.com/McGranahanLab/LCCE_workshop_2023/blob/master/support_illustrations/python/columns_description_in_python_18_0.png" data-canonical-src="https://github.com/McGranahanLab/LCCE_workshop_2023/blob/master/support_illustrations/python/columns_description_in_python_18_0.png" width="400" height="400" />


```python
plt.figure(figsize = (8, 6))
plt.rcParams['font.size'] = '14'

sns.histplot(clinical_df['cigs_perday'], binwidth = 5, color = 'black', linewidth=0)
plt.ylabel('Number of patients')
plt.xlabel('Number of cigarettes per day')
plt.title('Number of cigarettes per day')
plt.show() 
```

<img src="https://github.com/McGranahanLab/LCCE_workshop_2023/blob/master/support_illustrations/python/columns_description_in_python_19_0.png" data-canonical-src="https://github.com/McGranahanLab/LCCE_workshop_2023/blob/master/support_illustrations/python/columns_description_in_python_19_0.png" width="400" height="400" />

--------------------------------------------------------------------------------
# Pathology data 

TRACERx cohort consists of 421 patients, harbouring 432 genomically independent tumours. Each line in this data frame corresponds to one of these tumours, reporting clinical data and histological features.

## Reading data into Python 

```python
tumor_df = pyreadr.read_r('LCCE_converted_data/20221109_TRACERx421_all_tumour_df.rds')
tumor_df = pd.DataFrame(tumor_df[None])
```

## Column description


```python
tumor_df.head()
```




<div>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>tumour_id</th>
      <th>patient_id</th>
      <th>clinical_sex</th>
      <th>age</th>
      <th>ethnicity</th>
      <th>Histology_per_tumour_id_muttable</th>
      <th>histology_3</th>
      <th>LUAD_pred_subtype_with.IMA_per_tumour</th>
      <th>site_per_lesion</th>
      <th>pT_stage_per_lesion</th>
      <th>pN_stage_per_lesion</th>
      <th>size_pathology_per_lesion</th>
      <th>vascular_invasion_per_lesion</th>
      <th>pleural_invasion_per_lesion</th>
      <th>smoking_status_merged</th>
      <th>cigs_perday</th>
      <th>years_smoking</th>
      <th>pack_years</th>
      <th>is.family.lung</th>
      <th>pathologyTNM</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>CRUK0034</td>
      <td>CRUK0034</td>
      <td>Female</td>
      <td>68</td>
      <td>White- Irish</td>
      <td>Invasive adenocarcinoma</td>
      <td>LUAD</td>
      <td>acinar</td>
      <td>Right Upper Lobe</td>
      <td>2a</td>
      <td>0</td>
      <td>40</td>
      <td>Yes</td>
      <td>No</td>
      <td>Ex-Smoker</td>
      <td>20.0</td>
      <td>35</td>
      <td>35.000</td>
      <td>True</td>
      <td>IB</td>
    </tr>
    <tr>
      <th>1</th>
      <td>CRUK0150</td>
      <td>CRUK0150</td>
      <td>Male</td>
      <td>81</td>
      <td>White- British</td>
      <td>LCNEC</td>
      <td>Other</td>
      <td>NaN</td>
      <td>Left Upper Lobe</td>
      <td>3</td>
      <td>0</td>
      <td>75</td>
      <td>Yes</td>
      <td>No</td>
      <td>Ex-Smoker</td>
      <td>44.5</td>
      <td>49</td>
      <td>109.025</td>
      <td>False</td>
      <td>IIB</td>
    </tr>
    <tr>
      <th>2</th>
      <td>CRUK0159</td>
      <td>CRUK0159</td>
      <td>Male</td>
      <td>60</td>
      <td>White- British</td>
      <td>Invasive adenocarcinoma</td>
      <td>LUAD</td>
      <td>acinar</td>
      <td>Right Upper Lobe</td>
      <td>2a</td>
      <td>0</td>
      <td>36</td>
      <td>Yes</td>
      <td>Yes</td>
      <td>Smoker</td>
      <td>20.0</td>
      <td>38</td>
      <td>38.000</td>
      <td>False</td>
      <td>IB</td>
    </tr>
    <tr>
      <th>3</th>
      <td>CRUK0090</td>
      <td>CRUK0090</td>
      <td>Male</td>
      <td>65</td>
      <td>White- British</td>
      <td>Squamous cell carcinoma</td>
      <td>LUSC</td>
      <td>NaN</td>
      <td>Right Upper Lobe</td>
      <td>2a</td>
      <td>1</td>
      <td>35</td>
      <td>Yes</td>
      <td>Yes</td>
      <td>Ex-Smoker</td>
      <td>10.0</td>
      <td>35</td>
      <td>17.500</td>
      <td>False</td>
      <td>IIA</td>
    </tr>
    <tr>
      <th>4</th>
      <td>CRUK0045</td>
      <td>CRUK0045</td>
      <td>Male</td>
      <td>85</td>
      <td>White- British</td>
      <td>Invasive adenocarcinoma</td>
      <td>LUAD</td>
      <td>papillary</td>
      <td>Left Lower Lobe</td>
      <td>2a</td>
      <td>0</td>
      <td>48</td>
      <td>Yes</td>
      <td>Yes</td>
      <td>Ex-Smoker</td>
      <td>10.0</td>
      <td>25</td>
      <td>12.500</td>
      <td>False</td>
      <td>IB</td>
    </tr>
  </tbody>
</table>
</div>



The columns in the dataframe are the following:
* `patient_id` : unique patient identifier
* `tumour_id` : unique tumor identifier
* `clinical_sex`: patient sex
* `age` : patient age
* `ethnicity` : patient ethnicity. It is one of: `White- Irish`, `White- British`, `Caribbean`, `Black`, `White and Asian`, `White-European`, `White- Other`, `South American`, `Indian`, `Middle eastern`, `White and Black`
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


```python
tumor_df.head()
```




<div>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>tumour_id</th>
      <th>patient_id</th>
      <th>clinical_sex</th>
      <th>age</th>
      <th>ethnicity</th>
      <th>Histology_per_tumour_id_muttable</th>
      <th>histology_3</th>
      <th>LUAD_pred_subtype_with.IMA_per_tumour</th>
      <th>site_per_lesion</th>
      <th>pT_stage_per_lesion</th>
      <th>pN_stage_per_lesion</th>
      <th>size_pathology_per_lesion</th>
      <th>vascular_invasion_per_lesion</th>
      <th>pleural_invasion_per_lesion</th>
      <th>smoking_status_merged</th>
      <th>cigs_perday</th>
      <th>years_smoking</th>
      <th>pack_years</th>
      <th>is.family.lung</th>
      <th>pathologyTNM</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>CRUK0034</td>
      <td>CRUK0034</td>
      <td>Female</td>
      <td>68</td>
      <td>White- Irish</td>
      <td>Invasive adenocarcinoma</td>
      <td>LUAD</td>
      <td>acinar</td>
      <td>Right Upper Lobe</td>
      <td>2a</td>
      <td>0</td>
      <td>40</td>
      <td>Yes</td>
      <td>No</td>
      <td>Ex-Smoker</td>
      <td>20.0</td>
      <td>35</td>
      <td>35.000</td>
      <td>True</td>
      <td>IB</td>
    </tr>
    <tr>
      <th>1</th>
      <td>CRUK0150</td>
      <td>CRUK0150</td>
      <td>Male</td>
      <td>81</td>
      <td>White- British</td>
      <td>LCNEC</td>
      <td>Other</td>
      <td>NaN</td>
      <td>Left Upper Lobe</td>
      <td>3</td>
      <td>0</td>
      <td>75</td>
      <td>Yes</td>
      <td>No</td>
      <td>Ex-Smoker</td>
      <td>44.5</td>
      <td>49</td>
      <td>109.025</td>
      <td>False</td>
      <td>IIB</td>
    </tr>
    <tr>
      <th>2</th>
      <td>CRUK0159</td>
      <td>CRUK0159</td>
      <td>Male</td>
      <td>60</td>
      <td>White- British</td>
      <td>Invasive adenocarcinoma</td>
      <td>LUAD</td>
      <td>acinar</td>
      <td>Right Upper Lobe</td>
      <td>2a</td>
      <td>0</td>
      <td>36</td>
      <td>Yes</td>
      <td>Yes</td>
      <td>Smoker</td>
      <td>20.0</td>
      <td>38</td>
      <td>38.000</td>
      <td>False</td>
      <td>IB</td>
    </tr>
    <tr>
      <th>3</th>
      <td>CRUK0090</td>
      <td>CRUK0090</td>
      <td>Male</td>
      <td>65</td>
      <td>White- British</td>
      <td>Squamous cell carcinoma</td>
      <td>LUSC</td>
      <td>NaN</td>
      <td>Right Upper Lobe</td>
      <td>2a</td>
      <td>1</td>
      <td>35</td>
      <td>Yes</td>
      <td>Yes</td>
      <td>Ex-Smoker</td>
      <td>10.0</td>
      <td>35</td>
      <td>17.500</td>
      <td>False</td>
      <td>IIA</td>
    </tr>
    <tr>
      <th>4</th>
      <td>CRUK0045</td>
      <td>CRUK0045</td>
      <td>Male</td>
      <td>85</td>
      <td>White- British</td>
      <td>Invasive adenocarcinoma</td>
      <td>LUAD</td>
      <td>papillary</td>
      <td>Left Lower Lobe</td>
      <td>2a</td>
      <td>0</td>
      <td>48</td>
      <td>Yes</td>
      <td>Yes</td>
      <td>Ex-Smoker</td>
      <td>10.0</td>
      <td>25</td>
      <td>12.500</td>
      <td>False</td>
      <td>IB</td>
    </tr>
  </tbody>
</table>
</div>




```python
patient_by_subtype = tumor_df[['tumour_id', 'Histology_per_tumour_id_muttable']]
patient_by_subtype = patient_by_subtype.groupby('Histology_per_tumour_id_muttable').count()
patient_by_subtype = patient_by_subtype.reset_index()
patient_by_subtype = patient_by_subtype.sort_values('tumour_id')

plt.figure(figsize=(8, 6))
plt.rcParams['font.size'] = '14'

n_patients_subt_plots = sns.barplot(x = "Histology_per_tumour_id_muttable",
                                    y = "tumour_id", 
                                    data = patient_by_subtype,
                                    order = patient_by_subtype['Histology_per_tumour_id_muttable'])
for bar in n_patients_subt_plots.patches:
    n_patients_subt_plots.annotate(format(bar.get_height(), '.2f'),
                                  (bar.get_x() + bar.get_width() / 2,
                                   bar.get_height()), ha='center',
                                   va = 'center', size = 8,
                                   xytext = (0, 8),
                                   textcoords='offset points')
plt.ylabel('Number of tumors')
plt.xlabel('Histological subtype')
plt.xticks(rotation = 45, ha = 'right')
plt.title('Patients distribution across histological subtype')
plt.show() 
```

<img src="https://github.com/McGranahanLab/LCCE_workshop_2023/blob/master/support_illustrations/python/columns_description_in_python_28_0.png" data-canonical-src="https://github.com/McGranahanLab/LCCE_workshop_2023/blob/master/support_illustrations/python/columns_description_in_python_28_0.png" width="400" height="450" />


--------------------------------------------------------------------------------
# Somatic mutation data 

This table contains information about somatic mutations found across the cohort. Here mutations are reported on tumor level, i.e. even if a mutation appeared in just 1 tumor region in patient X, it will be linked in this table to patient X.

## Reading data into Python
The code below shows how to load mutational data in the memory of your computer.


```python
mut_table = pyreadr.read_r('LCCE_converted_data/20221109_TRACERx421_mutation_table.rds')
mut_table = pd.DataFrame(mut_table[None])
```


```python
mut_table.head()
```




<div>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>patient_id</th>
      <th>tumour_id</th>
      <th>mutation_id</th>
      <th>chr</th>
      <th>start</th>
      <th>stop</th>
      <th>ref</th>
      <th>var</th>
      <th>Hugo_Symbol</th>
      <th>func</th>
      <th>...</th>
      <th>AAChange</th>
      <th>GL_VAF</th>
      <th>GL_nAlt</th>
      <th>GL_depth</th>
      <th>ITHState</th>
      <th>PyCloneClonal_SC</th>
      <th>PyCloneCluster_SC</th>
      <th>cleanCluster_SC</th>
      <th>combTiming_SC</th>
      <th>DriverMut</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>CRUK0005</td>
      <td>CRUK0005</td>
      <td>CRUK0005:19:34291428:G</td>
      <td>chr19</td>
      <td>34291428</td>
      <td>34291428</td>
      <td>G</td>
      <td>T</td>
      <td>KCTD15</td>
      <td>intronic</td>
      <td>...</td>
      <td>NaN</td>
      <td>0</td>
      <td>0</td>
      <td>187</td>
      <td>1</td>
      <td>S</td>
      <td>3.0</td>
      <td>True</td>
      <td>subclonal</td>
      <td>False</td>
    </tr>
    <tr>
      <th>1</th>
      <td>CRUK0005</td>
      <td>CRUK0005</td>
      <td>CRUK0005:19:9084770:C</td>
      <td>chr19</td>
      <td>9084770</td>
      <td>9084770</td>
      <td>C</td>
      <td>A</td>
      <td>MUC16</td>
      <td>exonic</td>
      <td>...</td>
      <td>p.V2349L</td>
      <td>0.39</td>
      <td>2</td>
      <td>510</td>
      <td>1</td>
      <td>C</td>
      <td>2.0</td>
      <td>True</td>
      <td>early</td>
      <td>False</td>
    </tr>
    <tr>
      <th>2</th>
      <td>CRUK0005</td>
      <td>CRUK0005</td>
      <td>CRUK0005:1:2160418:G</td>
      <td>chr1</td>
      <td>2160418</td>
      <td>2160418</td>
      <td>G</td>
      <td>T</td>
      <td>SKI</td>
      <td>exonic</td>
      <td>...</td>
      <td>p.P71P</td>
      <td>0</td>
      <td>0</td>
      <td>114</td>
      <td>1</td>
      <td>C</td>
      <td>2.0</td>
      <td>True</td>
      <td>early</td>
      <td>False</td>
    </tr>
    <tr>
      <th>3</th>
      <td>CRUK0005</td>
      <td>CRUK0005</td>
      <td>CRUK0005:19:40095981:G</td>
      <td>chr19</td>
      <td>40095981</td>
      <td>40095981</td>
      <td>G</td>
      <td>T</td>
      <td>LGALS13</td>
      <td>exonic</td>
      <td>...</td>
      <td>p.G86C</td>
      <td>0</td>
      <td>0</td>
      <td>659</td>
      <td>1</td>
      <td>C</td>
      <td>2.0</td>
      <td>True</td>
      <td>early</td>
      <td>False</td>
    </tr>
    <tr>
      <th>4</th>
      <td>CRUK0005</td>
      <td>CRUK0005</td>
      <td>CRUK0005:19:41313703:C</td>
      <td>chr19</td>
      <td>41313703</td>
      <td>41313703</td>
      <td>C</td>
      <td>G</td>
      <td>RAB4B-EGLN2</td>
      <td>ncRNA_intronic</td>
      <td>...</td>
      <td>NaN</td>
      <td>0</td>
      <td>0</td>
      <td>894</td>
      <td>3</td>
      <td>S</td>
      <td>5.0</td>
      <td>True</td>
      <td>subclonal</td>
      <td>False</td>
    </tr>
  </tbody>
</table>
<p>5 rows × 22 columns</p>
</div>



* `patient_id` : unique patient identifier
* `tumour_id` : unique tumor identifier
> Please note that one patient can have 2 distinct genomic tumours. For example:


```python
mut_table[mut_table['patient_id'] == 'CRUK0223']['tumour_id'].unique()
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

##  Overview plots  <a class="anchor" id="Somatic-plots"></a>

Let's have a look at the distribution of number of mutations per tumor (also known as mutation burden):


```python
n_muts_per_tumor = mut_table.groupby('tumour_id')['mutation_id'].nunique()

plt.figure(figsize=(8, 6))
plt.rcParams['font.size'] = '14'

sns.histplot(n_muts_per_tumor, binwidth=100, color = 'black', linewidth = 0)
plt.xlabel('Number of mutations')
plt.ylabel('Number of tumours')
```




    Text(0, 0.5, 'Number of tumours')


<img src="https://github.com/McGranahanLab/LCCE_workshop_2023/blob/master/support_illustrations/python/columns_description_in_python_38_1.png" data-canonical-src="https://github.com/McGranahanLab/LCCE_workshop_2023/blob/master/support_illustrations/python/columns_description_in_python_38_1.png" width="400" height="400" />


Let's examine top 20 non-synonymously mutated genes:


```python
# select non-synonymously mutated genes
n_pats_per_gene = mut_table[mut_table['func'].isin(['exonic', 'exonic;splicing'])]
n_pats_per_gene = n_pats_per_gene[~ n_pats_per_gene['exonic.func'].isin(['synonymous', 'synonymous SNV', 'unknown'])] 
n_pats_per_gene = n_pats_per_gene[~ n_pats_per_gene['exonic.func'].isna()]

# compute number of patients in which each gene is mutated
n_pats_per_gene = n_pats_per_gene.groupby('Hugo_Symbol')['patient_id'].nunique().reset_index()

# select top 20
n_pats_per_gene = n_pats_per_gene.sort_values(by =  ['patient_id', 'Hugo_Symbol'], ascending=False).head(20)

# plot
fig, ax = plt.subplots(figsize=(8, 6))
n_pats_per_gene_plot = sns.barplot(data = n_pats_per_gene, 
                                   x = 'Hugo_Symbol',
                                   y = 'patient_id', 
                                   color = 'black',
                                   ax = ax)
plt.xticks(rotation=45, ha = 'right')

# add the annotation
ax.bar_label(ax.containers[-1], fmt='%.0f', label_type='edge', size = 8)

ax.set(ylabel='Number of patients', 
       xlabel = 'Gene', 
       title = 'Number of patients with mutated genes');

```

<img src="https://github.com/McGranahanLab/LCCE_workshop_2023/blob/master/support_illustrations/python/columns_description_in_python_40_0.png" data-canonical-src="https://github.com/McGranahanLab/LCCE_workshop_2023/blob/master/support_illustrations/python/columns_description_in_python_40_0.png" width="400" height="420" />



--------------------------------------------------------------------------------
# Somatic mutation data (per region)

The table loaded above in the [somatic mutation data](#Somatic-mutation-data) section describes mutations found in every tumor. However, due to tumor heterogeneity a more fine grained mutation data can be very useful. In this section a table containing somatic mutation data found in every section of a tumor is described. 

## Reading data into Python
The code below shows how to load mutational data in the memory of your computer and to simplify some columns for your convinience. 

```python
# read table into memory
mut_table_region = pyreadr.read_r('LCCE_converted_data/20221123_TRACERx421_mutation_table_region.rds')

mut_table_region = pd.DataFrame(mut_table_region[None])
```

## Column description


```python
mut_table_region.head()
```

<div>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>tumour_id</th>
      <th>RegionID</th>
      <th>is_lymphnode</th>
      <th>mutation_id</th>
      <th>var_count</th>
      <th>depth</th>
      <th>Is.present.region</th>
      <th>CCF_pyclone_SC</th>
      <th>CCF_phylo_SC</th>
      <th>mut_cpn_SC</th>
      <th>MajorCPN_SC</th>
      <th>MinorCPN_SC</th>
      <th>PyCloneCluster_SC</th>
      <th>PyCloneClonal_SC</th>
      <th>cleanCluster_SC</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>CRUK0005</td>
      <td>CRUK0005:R1</td>
      <td>False</td>
      <td>CRUK0005:19:34291428:G</td>
      <td>5.0</td>
      <td>159.0</td>
      <td>True</td>
      <td>0.54</td>
      <td>0.54</td>
      <td>0.54</td>
      <td>4.0</td>
      <td>2.0</td>
      <td>3.0</td>
      <td>S</td>
      <td>True</td>
    </tr>
    <tr>
      <th>1</th>
      <td>CRUK0005</td>
      <td>CRUK0005:R1</td>
      <td>False</td>
      <td>CRUK0005:19:9084770:C</td>
      <td>149.0</td>
      <td>498.0</td>
      <td>True</td>
      <td>1.16</td>
      <td>1.16</td>
      <td>4.57</td>
      <td>4.0</td>
      <td>0.0</td>
      <td>2.0</td>
      <td>C</td>
      <td>True</td>
    </tr>
    <tr>
      <th>2</th>
      <td>CRUK0005</td>
      <td>CRUK0005:R1</td>
      <td>False</td>
      <td>CRUK0005:1:2160418:G</td>
      <td>27.0</td>
      <td>171.0</td>
      <td>True</td>
      <td>0.96</td>
      <td>0.96</td>
      <td>2.37</td>
      <td>2.0</td>
      <td>1.0</td>
      <td>2.0</td>
      <td>C</td>
      <td>True</td>
    </tr>
    <tr>
      <th>3</th>
      <td>CRUK0005</td>
      <td>CRUK0005:R1</td>
      <td>False</td>
      <td>CRUK0005:19:40095981:G</td>
      <td>47.0</td>
      <td>507.0</td>
      <td>True</td>
      <td>1.21</td>
      <td>1.21</td>
      <td>1.25</td>
      <td>2.0</td>
      <td>0.0</td>
      <td>2.0</td>
      <td>C</td>
      <td>True</td>
    </tr>
    <tr>
      <th>4</th>
      <td>CRUK0005</td>
      <td>CRUK0005:R1</td>
      <td>False</td>
      <td>CRUK0005:19:41313703:C</td>
      <td>0.0</td>
      <td>616.0</td>
      <td>False</td>
      <td>0.00</td>
      <td>0.00</td>
      <td>0.00</td>
      <td>2.0</td>
      <td>0.0</td>
      <td>5.0</td>
      <td>S</td>
      <td>True</td>
    </tr>
  </tbody>
</table>
</div>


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


```python
mutation_coords = mut_table_region['mutation_id'].str.split(':', expand=True)
mutation_coords.columns = ['tumour_id', 'chr', 'pos', 'REF']
mutation_coords['pos'] = mutation_coords['pos'].astype(int)
mutation_coords.head()
```




<div>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>tumour_id</th>
      <th>chr</th>
      <th>pos</th>
      <th>REF</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>CRUK0005</td>
      <td>19</td>
      <td>34291428</td>
      <td>G</td>
    </tr>
    <tr>
      <th>1</th>
      <td>CRUK0005</td>
      <td>19</td>
      <td>9084770</td>
      <td>C</td>
    </tr>
    <tr>
      <th>2</th>
      <td>CRUK0005</td>
      <td>1</td>
      <td>2160418</td>
      <td>G</td>
    </tr>
    <tr>
      <th>3</th>
      <td>CRUK0005</td>
      <td>19</td>
      <td>40095981</td>
      <td>G</td>
    </tr>
    <tr>
      <th>4</th>
      <td>CRUK0005</td>
      <td>19</td>
      <td>41313703</td>
      <td>C</td>
    </tr>
  </tbody>
</table>
</div>



##  Overview plots  <a class="anchor" id="Somatic-mutation-region-plots"></a>

Let's have a quick look at the distribution of number of regions per tumor:


```python
n_regions_per_tumor = mut_table_region.groupby('tumour_id')['RegionID'].nunique().reset_index().rename({'RegionID' : 'n_regions'}, axis = 1)

plt.figure(figsize=(8, 6))
plt.rcParams['font.size'] = '14'

sns.histplot(data = n_regions_per_tumor,
             binwidth = 1,
              x = 'n_regions', 
             color = 'black', linewidth=0)
plt.xlabel('Number of regions')
plt.ylabel('Number of tumours')

```
<img src="https://github.com/McGranahanLab/LCCE_workshop_2023/blob/master/support_illustrations/python/columns_description_in_python_50_1.png" data-canonical-src="https://github.com/McGranahanLab/LCCE_workshop_2023/blob/master/support_illustrations/python/columns_description_in_python_50_1.png" width="400" height="400" />


Let's find and display overlaps of mutations between regions of `CRUK0005` tumor:


```python
cruk0005_mutations = mut_table_region[mut_table_region['tumour_id'] == 'CRUK0005'].copy()
cruk0005_mutations = cruk0005_mutations[cruk0005_mutations['Is.present.region']]

cruk0005_mutations = cruk0005_mutations[['RegionID', 'mutation_id']]
# regions = cruk0005_mutations['RegionID'].unique()
cruk0005_mutations['RegionID'] = cruk0005_mutations['RegionID'].replace('.*:', '', regex=True)
regions_mutations_dict = dict(cruk0005_mutations.groupby('RegionID')['mutation_id'].unique())

regions_mutations_dict = {x : set(y) for x,y in regions_mutations_dict.items()}
```


```python
fig, ax = plt.subplots(figsize=(10, 10))

ax.set_facecolor('white')
venn(regions_mutations_dict, 
     ax = ax,
     cmap = 'Set1', 
     fmt="{size}\n({percentage:.1f}%)")

ax.set_facecolor('white')
```

<img src="https://github.com/McGranahanLab/LCCE_workshop_2023/blob/master/support_illustrations/python/columns_description_in_python_53_0.png" data-canonical-src="https://github.com/McGranahanLab/LCCE_workshop_2023/blob/master/support_illustrations/python/columns_description_in_python_53_0.png" width="400" height="400" />


--------------------------------------------------------------------------------

# Somatic copy number alterations (SCNA) 


## Reading data into Python 
Out of all 1644 tumor regions, there were only 401 tumors for which it was possible to reconstruct phylogenetic trees (only tumors where the purity was sufficient to determine copy number states in at least two regions were retained), for a total of 1428 regions.

This table contains the information about SCNA detected in each tumor sample corresponding to a specific region, inferred from *WES* data. 


```python
# read table into memory
cna_table = pyreadr.read_r('LCCE_converted_data/20221109_TRACERx421_scna_table.rds')
# Obtan dataframe and rename column sample to RegionID
cna_table = pd.DataFrame(cna_table[None])
```

## Column description 


```python
cna_table.head()
```




<div>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>patient_id</th>
      <th>tumour_id</th>
      <th>RegionID</th>
      <th>chr</th>
      <th>startpos</th>
      <th>endpos</th>
      <th>n.het</th>
      <th>cnTotal</th>
      <th>nMajor</th>
      <th>nMinor</th>
      <th>Ploidy</th>
      <th>ACF</th>
      <th>nAraw</th>
      <th>nBraw</th>
      <th>cpn_event_vs_ploidy</th>
      <th>MSAI</th>
      <th>samp_used_to_phase</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>CRUK0005</td>
      <td>CRUK0005</td>
      <td>CRUK0005:R1</td>
      <td>1</td>
      <td>762273</td>
      <td>2252860</td>
      <td>73</td>
      <td>3</td>
      <td>2</td>
      <td>1</td>
      <td>3.131282</td>
      <td>0.15</td>
      <td>2.463756</td>
      <td>1.184761</td>
      <td>neutral</td>
      <td>False</td>
      <td>CRUK0005_SU_T1-R2</td>
    </tr>
    <tr>
      <th>1</th>
      <td>CRUK0005</td>
      <td>CRUK0005</td>
      <td>CRUK0005:R1</td>
      <td>1</td>
      <td>2252970</td>
      <td>2527412</td>
      <td>26</td>
      <td>2</td>
      <td>2</td>
      <td>0</td>
      <td>3.131282</td>
      <td>0.15</td>
      <td>1.645818</td>
      <td>0.284001</td>
      <td>neutral</td>
      <td>False</td>
      <td>CRUK0005_SU_T1-R2</td>
    </tr>
    <tr>
      <th>2</th>
      <td>CRUK0005</td>
      <td>CRUK0005</td>
      <td>CRUK0005:R1</td>
      <td>1</td>
      <td>2527437</td>
      <td>2700215</td>
      <td>12</td>
      <td>3</td>
      <td>2</td>
      <td>1</td>
      <td>3.131282</td>
      <td>0.15</td>
      <td>2.187291</td>
      <td>0.956066</td>
      <td>neutral</td>
      <td>False</td>
      <td>CRUK0005_SU_T1-R3</td>
    </tr>
    <tr>
      <th>3</th>
      <td>CRUK0005</td>
      <td>CRUK0005</td>
      <td>CRUK0005:R1</td>
      <td>1</td>
      <td>2700332</td>
      <td>28531815</td>
      <td>600</td>
      <td>3</td>
      <td>2</td>
      <td>1</td>
      <td>3.131282</td>
      <td>0.15</td>
      <td>1.725844</td>
      <td>0.708290</td>
      <td>neutral</td>
      <td>False</td>
      <td>CRUK0005_SU_T1-R2</td>
    </tr>
    <tr>
      <th>4</th>
      <td>CRUK0005</td>
      <td>CRUK0005</td>
      <td>CRUK0005:R1</td>
      <td>1</td>
      <td>28534782</td>
      <td>29649999</td>
      <td>11</td>
      <td>3</td>
      <td>2</td>
      <td>1</td>
      <td>3.131282</td>
      <td>0.15</td>
      <td>1.711109</td>
      <td>0.695610</td>
      <td>neutral</td>
      <td>False</td>
      <td>CRUK0005_SU_T1-R2</td>
    </tr>
  </tbody>
</table>
</div>



The columns are the following:
* `patient_id` : unique patient identifier
* `tumour_id` : unique tumor identifier
> Please note that one patient can have 2 distinct genomic tumours. For example:


```python
cna_table[cna_table['patient_id'] == 'CRUK0223']['tumour_id'].unique()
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

## Reading data into Python

All signature counts files are all located in the folder `LCCE_converted_data/20221110_TRACERx421_mutationSignature_counts`


```python
c_perRegion = pyreadr.read_r('LCCE_converted_data/20221110_TRACERx421_mutationSignature_counts/signature_counts_perRegion.rds')
c_perRegion = pd.DataFrame(c_perRegion[None])

c_perTumour = pyreadr.read_r('LCCE_converted_data/20221110_TRACERx421_mutationSignature_counts/signature_counts_perTumour.rds')
c_perTumour = pd.DataFrame(c_perTumour[None])

c_subcl_perRegion = pyreadr.read_r('LCCE_converted_data/20221110_TRACERx421_mutationSignature_counts/signature_counts_subclonalMuts_perRegion.rds')
c_subcl_perRegion = pd.DataFrame(c_subcl_perRegion[None])
```

## Column description 

There are six tables in the directory `LCCE_converted_data/20221110_TRACERx421_mutationSignature_counts`:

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

## Reading data into Python 


```python
w_perRegion = pyreadr.read_r('LCCE_converted_data/20221110_TRACERx421_mutationSignature_weights/signature_weights_perRegion.rds')
w_perRegion = pd.DataFrame(w_perRegion[None])

w_perTumour = pyreadr.read_r('LCCE_converted_data/20221110_TRACERx421_mutationSignature_weights/signature_weights_perTumour.rds')
w_perTumour = pd.DataFrame(w_perTumour[None])

w_subcl_perRegion = pyreadr.read_r('LCCE_converted_data/20221110_TRACERx421_mutationSignature_weights/signature_weights_subclonalMuts_perRegion.rds')
w_subcl_perRegion = pd.DataFrame(w_subcl_perRegion[None])
```

## Column description 

There are six tables in the directory `LCCE_converted_data/20221110_TRACERx421_mutationSignature_weights`:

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


```python
expression_normalised = pyreadr.read_r('LCCE_converted_data/20221014_transcriptomic_DATA_2022-10-18_vst_counts.rds')
expression_normalised = pd.DataFrame(expression_normalised[None])
```

## Column description 


```python
expression_normalised.head()
```




<div>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>gene_id</th>
      <th>CRUK0001:R1</th>
      <th>CRUK0001:R3</th>
      <th>CRUK0003:N1</th>
      <th>CRUK0003:R1</th>
      <th>CRUK0003:R2</th>
      <th>CRUK0003:R3</th>
      <th>CRUK0003:R4</th>
      <th>CRUK0003:R6</th>
      <th>CRUK0004:N1</th>
      <th>...</th>
      <th>CRUK0810:R8</th>
      <th>CRUK0817:R1</th>
      <th>CRUK0817:R2</th>
      <th>CRUK0817:R3</th>
      <th>CRUK0817:R4</th>
      <th>CRUK0861:R1</th>
      <th>CRUK0861:R2</th>
      <th>CRUK0872:R2</th>
      <th>CRUK0872:R3</th>
      <th>CRUK0893:R2</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>A1BG</td>
      <td>6.300184</td>
      <td>6.162286</td>
      <td>6.856617</td>
      <td>5.958781</td>
      <td>6.357624</td>
      <td>6.821905</td>
      <td>5.902041</td>
      <td>6.401399</td>
      <td>6.432464</td>
      <td>...</td>
      <td>7.834920</td>
      <td>7.465417</td>
      <td>8.034020</td>
      <td>8.785558</td>
      <td>7.053750</td>
      <td>5.417938</td>
      <td>5.156235</td>
      <td>6.854803</td>
      <td>7.461703</td>
      <td>7.713047</td>
    </tr>
    <tr>
      <th>1</th>
      <td>A1BG-AS1</td>
      <td>7.299841</td>
      <td>6.776151</td>
      <td>7.279843</td>
      <td>5.725312</td>
      <td>6.628837</td>
      <td>6.500208</td>
      <td>6.530271</td>
      <td>6.766143</td>
      <td>6.658945</td>
      <td>...</td>
      <td>7.129082</td>
      <td>7.345260</td>
      <td>6.228153</td>
      <td>7.489663</td>
      <td>6.868048</td>
      <td>5.379690</td>
      <td>4.908129</td>
      <td>8.152088</td>
      <td>7.981795</td>
      <td>7.574490</td>
    </tr>
    <tr>
      <th>2</th>
      <td>A1CF</td>
      <td>5.301922</td>
      <td>4.889601</td>
      <td>5.095236</td>
      <td>5.995519</td>
      <td>5.815590</td>
      <td>5.182863</td>
      <td>5.784206</td>
      <td>5.318932</td>
      <td>5.151936</td>
      <td>...</td>
      <td>5.460921</td>
      <td>12.506811</td>
      <td>11.830910</td>
      <td>12.260495</td>
      <td>12.199272</td>
      <td>4.709863</td>
      <td>5.157511</td>
      <td>4.430448</td>
      <td>4.937201</td>
      <td>4.895586</td>
    </tr>
    <tr>
      <th>3</th>
      <td>A2M</td>
      <td>15.720134</td>
      <td>16.469908</td>
      <td>16.638460</td>
      <td>14.573329</td>
      <td>13.801763</td>
      <td>15.041881</td>
      <td>15.030110</td>
      <td>15.372627</td>
      <td>17.019262</td>
      <td>...</td>
      <td>14.729034</td>
      <td>16.455774</td>
      <td>15.551857</td>
      <td>16.364214</td>
      <td>14.191571</td>
      <td>11.119586</td>
      <td>11.633414</td>
      <td>12.830827</td>
      <td>13.161700</td>
      <td>14.686122</td>
    </tr>
    <tr>
      <th>4</th>
      <td>A2M-AS1</td>
      <td>7.445299</td>
      <td>7.508788</td>
      <td>8.440294</td>
      <td>7.400676</td>
      <td>7.310232</td>
      <td>7.244854</td>
      <td>7.354586</td>
      <td>7.915736</td>
      <td>7.640877</td>
      <td>...</td>
      <td>8.192547</td>
      <td>6.552023</td>
      <td>7.264658</td>
      <td>6.549136</td>
      <td>6.698869</td>
      <td>5.675605</td>
      <td>5.442307</td>
      <td>7.161121</td>
      <td>6.606680</td>
      <td>6.467002</td>
    </tr>
  </tbody>
</table>
<p>5 rows × 998 columns</p>
</div>



The table has following structure:

* Column `gene_id` contains gene name normalised RNA counts for which are presented in each row  
* Other columns denote the tumor region where the sample was taken from. Clinical and pathological information for the samples can be derived from [`clinical_df`](https://github.com/McGranahanLab/LCCE_workshop_2023/wiki/R:-data-description-&-management#clinical-data) and [`tumor_df`](https://github.com/McGranahanLab/LCCE_workshop_2023/wiki/R:-data-description-&-management#pathology-data) described above by using column name as `RegionID`. **Columns whose name contains ":N" correspond to normal samples.**

# Differential expression data

In order to help you uncover genes that play key roles in specific cancer related biological processes, a differentical expression analysis was performed. The three main condacted comparisons were:

* tumor versus normal - a comparison between all tumor samples and all normal samples, see `de_tumor_vs_normal` table below 
* smoking - a comparison between samples derived from patients with various smoking status. Foe example, all never smokers vs all smokers. See `de_smoking` table below.
* stages - a comparison between samples derived from patients with various cancer stages, i.e. stage IA vs stage IB. See `stages` table below.

## Reading data into Python

All differential expression tables are read from the web and do not require download:

* tumor versus normal 



```python
de_tumor_vs_normal = pd.read_csv('https://www.dropbox.com/s/tfqviec7nqus3eu/TRACERx_normal_vs_tumor_limma_voom_results.csv?dl=1')

```


* smoking



```python
de_smoking = pd.read_csv('https://www.dropbox.com/s/krk3yiybv6pk7ve/TRACERx_smoking_limma_voom_results.csv?dl=1')

```

* stages


```python
stages = pd.read_csv('https://www.dropbox.com/s/5pvhxgorwkhw3uo/TRACERx_stages_limma_voom_results.csv?dl=1')

```

## Column description <a class="anchor" id="Differential-expression-Columns"></a>
All three tables have the same columns outlined below



```python
de_tumor_vs_normal.head()
```

<div>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>logFC</th>
      <th>AveExpr</th>
      <th>t</th>
      <th>P.Value</th>
      <th>adj.P.Val</th>
      <th>B</th>
      <th>coef</th>
      <th>gene_id</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>-5.799081</td>
      <td>-3.453974</td>
      <td>-43.075124</td>
      <td>5.180671e-152</td>
      <td>8.988983e-148</td>
      <td>333.998649</td>
      <td>tumour - normal</td>
      <td>LINC01996</td>
    </tr>
    <tr>
      <th>1</th>
      <td>-6.446966</td>
      <td>4.177331</td>
      <td>-42.564829</td>
      <td>2.566683e-150</td>
      <td>2.226726e-146</td>
      <td>333.333618</td>
      <td>tumour - normal</td>
      <td>AGER</td>
    </tr>
    <tr>
      <th>2</th>
      <td>-3.657807</td>
      <td>4.323172</td>
      <td>-41.122688</td>
      <td>1.864523e-145</td>
      <td>1.078378e-141</td>
      <td>322.138355</td>
      <td>tumour - normal</td>
      <td>FHL1</td>
    </tr>
    <tr>
      <th>3</th>
      <td>-2.982085</td>
      <td>1.958839</td>
      <td>-40.239148</td>
      <td>2.001835e-142</td>
      <td>8.545676e-139</td>
      <td>315.142177</td>
      <td>tumour - normal</td>
      <td>ARHGAP6</td>
    </tr>
    <tr>
      <th>4</th>
      <td>-3.962091</td>
      <td>4.472150</td>
      <td>-40.213101</td>
      <td>2.462589e-142</td>
      <td>8.545676e-139</td>
      <td>314.955008</td>
      <td>tumour - normal</td>
      <td>RTKN2</td>
    </tr>
  </tbody>
</table>
</div>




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


## Overview plots
Let's have a look at differential expression between tumor and normal samples. The plot below shows log2 fold change and adjusted p-values with down regulated genes marked in red and upregulated genes marked in green. Top 10 upregulated and downregulated genes (selected on base of log2FC) are labeled.





```python
de_tumor_vs_normal['de_status'] = 'not de'
de_tumor_vs_normal.loc[(de_tumor_vs_normal['logFC'] > 1) &
                   (de_tumor_vs_normal['adj.P.Val'] < 0.05), 'de_status'] = 'up-regulated'
de_tumor_vs_normal.loc[(de_tumor_vs_normal['logFC'] < -1) &
                   (de_tumor_vs_normal['adj.P.Val'] < 0.05), 'de_status'] = 'down-regulated'

```


```python
de_tumor_vs_normal.tail()
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>logFC</th>
      <th>AveExpr</th>
      <th>t</th>
      <th>P.Value</th>
      <th>adj.P.Val</th>
      <th>B</th>
      <th>coef</th>
      <th>gene_id</th>
      <th>de_status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>17346</th>
      <td>0.000501</td>
      <td>-0.281178</td>
      <td>0.002820</td>
      <td>0.997751</td>
      <td>0.997981</td>
      <td>-7.517577</td>
      <td>tumour - normal</td>
      <td>DMGDH</td>
      <td>not de</td>
    </tr>
    <tr>
      <th>17347</th>
      <td>-0.000113</td>
      <td>4.085247</td>
      <td>-0.002579</td>
      <td>0.997944</td>
      <td>0.998116</td>
      <td>-8.341478</td>
      <td>tumour - normal</td>
      <td>CEP95</td>
      <td>not de</td>
    </tr>
    <tr>
      <th>17348</th>
      <td>-0.000070</td>
      <td>5.079142</td>
      <td>-0.001869</td>
      <td>0.998510</td>
      <td>0.998625</td>
      <td>-8.457829</td>
      <td>tumour - normal</td>
      <td>COG3</td>
      <td>not de</td>
    </tr>
    <tr>
      <th>17349</th>
      <td>-0.000093</td>
      <td>4.992952</td>
      <td>-0.001608</td>
      <td>0.998718</td>
      <td>0.998776</td>
      <td>-8.450263</td>
      <td>tumour - normal</td>
      <td>MBD6</td>
      <td>not de</td>
    </tr>
    <tr>
      <th>17350</th>
      <td>0.000031</td>
      <td>0.769830</td>
      <td>0.000260</td>
      <td>0.999793</td>
      <td>0.999793</td>
      <td>-7.709611</td>
      <td>tumour - normal</td>
      <td>CCDC74A</td>
      <td>not de</td>
    </tr>
  </tbody>
</table>
</div>

```python

# from adj
# select top 10 
de_tumor_vs_normal = de_tumor_vs_normal.sort_values(by = ['logFC', 'adj.P.Val'])

de_tumor_vs_normal['-log10(adj.P.Val)'] = np.log10(de_tumor_vs_normal['adj.P.Val']) * (-1)

de_tumor_vs_normal_top10 = pd.concat([de_tumor_vs_normal.head(10), de_tumor_vs_normal.tail(10)])

plt.figure(figsize=(6,6))
sns.scatterplot(data = de_tumor_vs_normal, 
                x = 'logFC', 
                y = '-log10(adj.P.Val)', 
                hue = 'de_status', linewidth=0,
                s = 8, palette = ['red', 'grey', 'green'])
texts = []
for i in range(de_tumor_vs_normal_top10.shape[0]):
    texts.append(plt.text(x = de_tumor_vs_normal_top10['logFC'].values[i], 
             y = de_tumor_vs_normal_top10['-log10(adj.P.Val)'].values[i],
            s = de_tumor_vs_normal_top10['gene_id'].values[i],
            bbox=dict(facecolor='white', pad =1), size = 8))


plt.show()
```

<img src="https://github.com/McGranahanLab/LCCE_workshop_2023/blob/master/support_illustrations/python/columns_description_in_python_90_0.png" data-canonical-src="https://github.com/McGranahanLab/LCCE_workshop_2023/blob/master/support_illustrations/python/columns_description_in_python_90_0.png" width="400" height="400" />

