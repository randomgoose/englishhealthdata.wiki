

## sim_av_tumour
- **CANCERID**: Unique tumour ID in ENCORE. A patient can have more than one type of tumour hence the number of tumours is greater than the number of patients.
- **PATIENTID**: Unique patient ID in ENCORE<sup>1</sup>.
- **DIAGNOSISDATEBEST**: Diagnosis date of the patient, as defined by the UKACR<sup>2</sup>. Diagnosis date best is calculated as the average of diagnosisdate1 and diagnosisdate2 when dates are ambiguous.
- **SITE_ICD10_O2**: The topography code describes the site of origin of the neoplasms and in this field is mapped to a 4-character ICD-10-O2 code.
- **SITE_ICD10_O2_3CHAR**: 
The topography code describes the site of origin of the neoplasms and in this field is mapped to a 3-character ICD-10-O2 code.
- **SITE_CODED**: Site of the cancer, in the coding system that the tumour was originally coded in.
- **MORPH_ICD10_O2**: Morphology of the cancer, in the ICD-10-O2 system.
- **BEHAVIOUR_ICD10_O2**: Behaviour of the cancer, in the ICD-10-O2 system.
- **T_BEST**: T stage flagged by the registry as the ‘best’ T stage.
- N_BEST
- M_BEST
- STAGE_BEST
- STAGE_BEST_SYSTEM
- GRADE
- AGE
- SEX
- CREG_CODE
- LINKNUMBER
- SCREENINGSTATUSFULL_CODE
- ER_STATUS
- ER_SCORE
- PR_STATUS
- PR_SCORE
- HER2_STATUS
- CANCERCAREPLANINTENT
- PERFORMANCESTATUS
- CNS
- ACE27
- GLEASON_PRIMARY
- GLEASON_SECONDARY
- GLEASON_TERTIARY
- GLEASON_COMBINED
- DATE_FIRST_SURGERY
- LATERALITY
- QUINTILE_2015

## Links
[Simulacrum](https://simulacrum.healthdatainsight.org.uk/)

[CAS Explorer](https://www.cancerdata.nhs.uk/explorer/cas_columns/SITE_CODED)
