## Clinical data <a class="anchor" id="Clinical"></a>

[Scroll up](#TOC) 

### Reading data into R <a class="anchor" id="Clinical-Reading"></a>
TRACERx cohort consists of 421 patients. Each line in this dataframe corresponds to one of these patients, reporting clinical data.


```R
clinical_df = readRDS('figurecode/data/20221109_TRACERx421_all_patient_df.rds')
# rename columns to match ones in mutation table and cna.
# Please do not skip this step
colnames(clinical_df) = gsub('^cruk_id$', 'patient_id', colnames(clinical_df))
# remove excess columns, please do not skip this step
clinical_df$tumour_id_muttable_cruk = NULL
clinical_df$tumour_id_per_patient = NULL
```

### Column description <a class="anchor" id="Clinical-Columns"></a>


```R
head(clinical_df)
```


<table class="dataframe">
<caption>A data.frame: 6 × 48</caption>
<thead>
	<tr><th></th><th scope=col>patient_id</th><th scope=col>age</th><th scope=col>sex</th><th scope=col>ethnicity</th><th scope=col>cigs_perday</th><th scope=col>years_smoking</th><th scope=col>packyears</th><th scope=col>smoking_status_merged</th><th scope=col>is.family.lung</th><th scope=col>ECOG_PS</th><th scope=col>⋯</th><th scope=col>os_time</th><th scope=col>cens_dfs</th><th scope=col>dfs_time</th><th scope=col>cens_dfs_any_event</th><th scope=col>dfs_time_any_event</th><th scope=col>cens_lung_event</th><th scope=col>lung_event_time</th><th scope=col>Relapse_cat</th><th scope=col>Relapse_cat_new</th><th scope=col>tx100</th></tr>
	<tr><th></th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;fct&gt;</th><th scope=col>&lt;lgl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>⋯</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;fct&gt;</th><th scope=col>&lt;lgl&gt;</th></tr>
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
* `ECOG_PS` : (?)
* `pathologyTNM` : (?)
* `pT_stage_per_lesion` : tumor stage, please see [CRUK TNM staging page](https://www.cancerresearchuk.org/about-cancer/lung-cancer/stages-types-grades/tnm-staging) for the detailed description
* `pN_stage_per_lesion` : lymph node stage, please see [CRUK TNM staging page](https://www.cancerresearchuk.org/about-cancer/lung-cancer/stages-types-grades/tnm-staging) for the detailed description
* `LVI_per_patient` : if patient had lymphovascular invasion (LVI)
* `PL_per_patient` : (?)
* `margin_status_per_patient` : (?)
* `size_pathology_per_patient` : size of the tumor, in mm
* `Surgery_type` : surgery performed on patient. Can be one of `Lobectomy`,`Segmentectomy`, `wedge resection`, `Bilobectomy`, `Pneumonectomy`, `Lobectomy and wedge resection`, `Lingulectomy`.
* `histology_lesion1` : histological subtype of the first lesion, one of `Invasive adenocarcinoma`, `LCNEC`, `Squamous cell carcinoma`,`Pleomorphic carcinoma`, `Adenosquamous carcinoma`, `Carcinosarcoma`, `combined LUAD and LCNEC`, `Large cell carcinoma`, `Collision LUAD and LUSC`.
* `histology_lesion1_merged` : (?)
* `lesion1_sampled` : logical indicator whether first lesion was sampled
* `histology_lesion2` : histological subtype of the second lesion, one of `Minimally invasive adenocarcinoma`, `Lesion1: collision tumour`, `Invasive adenocarcinoma`, `Unknown`, `Squamous cell carcinoma`, `Carcinoid` (when sampled)
* `lesion2_sampled` : logical indicator whether second lesion was sampled
* `histology_multi_full` : (?)
* `histology_multi_full_genomically.confirmed` : (?)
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
* `cens_dfs` : indicates, if patient was censored due to death
* `dfs_time` : death time
* `cens_dfs_any_event` : (?)
* `dfs_time_any_event` : (?)
* `cens_lung_event` : (?)
* `lung_event_time` : (?)
* `Relapse_cat` : physical location of relapse tumor, one of `Second primary lung`, `Intrathoracic`, `Intra & Extra`, `Other second primary`, `Extrathoracic`, `Missing data`
* `Relapse_cat_new` : updated physical location of relapse tumor, one of `No rec`, `Intrathoracic`, `Intra & Extra`, `Extrathoracic`, `Unknown Site`
* `tx100` : logical indicator of patient's participation in TRACERx 100 cohort

###  Overview plots  <a class="anchor" id="Clinical-plots"></a>
Let's have a look at patients' distribution across age, sex, ethnicity, number of cigarettes per day and overall pack years


```R
ggplot(data = clinical_df, aes(x = age)) + 
       geom_histogram(binwidth = 1) + 
       ylab('Number of patients') +
       ggtitle("patients' distribution across age") +
       theme_classic(base_size = 20)
```
