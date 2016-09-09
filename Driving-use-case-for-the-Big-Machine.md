The driving scientific use case is Cardio-Oncology for which we need to integrate data from at Cardiology and Oncology. This use case was chosen as it forces data from both departments to be available for research.

## Interplay between cardiology and (radiation) oncology in lung cancer patients
Cardio-oncology is the discipline that focuses on the intersection of cardiovascular disease and cancer. With the prognosis for many cancers improving, we are seeing an appropriate sharpening of focus on the cardiovascular risks of patients, which are treated for thoracic cancers, as well as a growing recognition of the impact this competing morbidity has on both short and long-term health outcomes. 

Careful attention to past cardiovascular history and risk profiling is thus required to optimise the treatment of patients undergoing cancer treatment. Many therapeutic strategies targeting cancer, such as radiotherapy, are potentially cardiotoxic and will result in therapy-induced heart failure during follow-up. As an example, the recent randomized RTOG-0617 trial which tried to escalate the radiation dose to lung cancer patients to control more tumors failed to prove improved survival with suggestions of cardiac deaths being a major factor (http://dx.doi.org/10.1016/S1470-2045(14)71207-0). 

Vice versa, from prior work we know that cardiac comorbidities are a predictor for radiation induced long toxicity after radiotherapy for lung cancer (http://dx.doi.org/10.1016/j.radonc.2013.08.035)

To early recognize this interplay between pulmonary and cardiovascular outcomes instigated by cancer treatments, in particular radiotherapy, we propose a multi-scale approach that integrates clinical and imaging biomarkers into a prediction model for risk stratification of cancer therapy-related cardiac and lung toxicity. We believe that the combination of data from Oncology and especially Radiation Oncology and Cardiology is expected to improve prediction models to predict which lung cancer patients are at risk of sever cardiac and lung toxicity after (chemo)radiotherapy.

## Wishlist of data elements to be put into the Big Machine
To learn a prediction model which can predict cardiac and lung toxicity, ideally the following data elements are needed in the big machine

Patient related
* Age at the start of cancer therapy
* Gender
* Smoking status
* ECOG performance status
* Lung function (FEV1, DLCO)
* Charlson Comorbidity Index
* Pre-existing dyspnea (CTCv4)

Cancer related
* Cancer diagnosis
* Cancer diagnosis date
* Histopathology
* TNM
* Overall stage
* Tumor location
* Tumor size

Heart disease related
* Heart disease diagnosis
* Heart disease diagnosis date
* Cardiac function (ejection fraction)

Cancer therapy related
* Chemotherapy
* Surgery
* Overall treatment time
* Prescribed dose
* Equivalent dose (EQD2,t)
* Dose per fraction
* Mean heart dose
* Mean lung dose

Outcomes
* Survival
* Local control
* Radiation pneuomonitis
* Acute dyspnea (CTCv4)
* Late dyspnea (CTCv4)
* Cause of death (cancer, cardiac, other)