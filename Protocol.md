# Background

In early 2020 the OHDSI community held a 'study-a-thon' that included developing prediction models that could identify patients at high risk of serious COVID-19 outcomes. At the time there was insufficient COVID-19 data to develop the models, so the community decided to use patients with influenza as a proxy. The models developed on influenza patients were then validated on the small amount of patients' data who had COVID-19 across the OHDSI network.  Some of the models performed well and this work was published in BMC Medical Research Methodology [here](https://bmcmedresmethodol.biomedcentral.com/articles/10.1186/s12874-022-01505-z). These prediction models were used by some countries to help prioritize COVID-19 interventions. 

It is commonly known that prediction model performance, especially calibration, deteriorates over time. This is often due to changes in medication and the way data are recorded. COVID-19 has had various strains over time and vaccinations were introduced at the end of 2020.  These factors are likely to have impacted the performance of the models. It is of interest to see how the discrimination and calibration of the COVID-19 models changed over time, between the development in early 2020 to the end of 2023. In this study we will apply the OHDSI COVID-19 models to 3-month time windows from model development until the end of 2023 to calculate model performance. We will implement the models on patients with influenza (the population used to develop the models) and patients with COVID-19 (the population of interest for the models). We will then investigate whether we can see the general deterioration in addition to the impact of different strains and the vaccinations on the different model performances.

This research is of interest, as it will provide information to guide model updating, which will be beneficial if any new pandemic occurs in the future. This research will focus on how model performance changes over time and help answer whether model updating is required and when model updating should be implemented. We hope to use this insight to answer how best to implement model updating in future research.

# Methods

## Data

This study requires data to be mapped to the OMOP common data model (CDM).  

## Models

Five different prediction tasks were addressed by OHDSI in 2020. LASSO logistic regression models using thousands of candidate predictors (age in 5-year bins, sex, and historic records of drugs/conditions prior to index) were developed and then simplified into score-based models using a handful of key predictors. We aim to investigate the full LASSO logistic regression models in addition to the five simple score-based models.

### Task 1: Hospitalization within 30 days in patients with an outpatient visit and covid/flu like symptoms or positive test

This model aimed to predict which patients with COVID-19 during an outpatient visit would require hospitalization for COVID-19. Due to the model being developed early in the pandemic, there was a lack of recording of COVID-19 tests in the data. Therefore, the model was developed using a target population consisting of patients with influenza or influenza symptoms during an outpatient visit, with the outpatient visit being index date. The outcome was being hospitalized within 30 days of the outpatient visit (index).

The intended target population is patients with a COVID-19 positive tests during an outpatient visit. The intended outcome is the same, being hospitalized within 30 days of the outpatient visit.

### Task 2: Hospitalization with severe complications (ICU/death) within 30 days in patients with an outpatient visit and covid/flu like symptoms or positive test

This model aimed to predict which patients with COVID-19 during an outpatient visit would require hospitalization for severe outcomes due to COVID-19 (requiring ventilation and/or ICU or death). Due to the model being developed early in the pandemic, there was a lack of recording of COVID-19 tests in the data. Therefore, the model was developed using a target population consisting of patients with influenza or influenza symptoms during an outpatient visit, with the outpatient visit being index date. The outcome was being hospitalized and requiring ventilation/ICU or death within 30 days of the outpatient visit (index).

The intended target population is patients with a COVID-19 positive tests during an outpatient visit. The intended outcome is the same, being hospitalized and requiring ventilation/ICU or death within 30 days of the outpatient visit.

### Task 3: Hospitalization with death within 30 days in patients with an outpatient visit and covid/flu like symptoms or positive test

This model aimed to predict which patients with COVID-19 during an outpatient visit would die due to COVID-19. Due to the model being developed early in the pandemic, there was a lack of recording of COVID-19 tests in the data. Therefore, the model was developed using a target population consisting of patients with influenza or influenza symptoms during an outpatient visit, with the outpatient visit being index date. The outcome was death within 30 days of the outpatient visit (index). Therefore the outcome did not require hospitalization unlike Task 2. This accounted for hospitals being too busy at the start of the pandemic resulting in some patients being unable to be hospitalized. 

The intended target population is patients with a COVID-19 positive tests during an outpatient visit.  The intended outcome is the same, death within 30 days of the outpatient visit.

### Task 4: Severe complications (ICU/death) within 30 days in patients hospitalized with pneumonia

This model aimed to predict which patients hospitalized with COVID-19 would have severe complications. Due to the model being developed early in the pandemic, there was a lack of recording of COVID-19 tests in the data. Therefore, the model was developed using a target population consisting of patients with pneumonia during an inpatient visit, with the inpatient visit being index date. The outcome was ventilation requirement and/or ICU visit or death within 30 days of the inpatient visit (index).  

The intended target population is patients with pneumonia during an inpatient visit. The intended outcome is the same, ventilation requirement and/or ICU visit or death within 30 days of the inpatient visit. This task is valid for influenza and COVID patients.


### Task 5: Death within 30 days in patients hospitalized with pneumonia

This model aimed to predict which patients hospitalized with COVID-19 would die due to COVID-19. Due to the model being developed early in the pandemic, there was a lack of recording of COVID-19 tests in the data. Therefore, the model was developed using a target population consisting of patients with pneumonia during an inpatient visit, with the inpatient visit being index date. The outcome was death within 30 days of the inpatient visit (index). 

The intended target population is patients with pneumonia during an inpatient visit. The intended outcome is the same, death within 30 days of the inpatient visit. This task is valid for influenza and COVID patients.

## Performance Metrics

The two main prediction model metrics are calibration and discrimination. We will investigate the area under the receiver operating characteristic (AUROC) as a measure of overall discrimination and calibration-in-the-large and E-statistic as measures of calibration. In addition, we will calculate the brier score and the sensitivity/specificity/PPV/NPV at 100 different thresholds.

## Analysis

We will create 3-month time windows starting on 1st of January 2020 and ending at end of May 2023, which aligns with when the World Health Organization issued a public health emergency (20th of January 2020 to 5th of May 2023). We will extract the target populations of interest restricted to each 3-month time period from the retrospective OMOP data, apply the 5 LASSO models and 5 simple score-based models to the time-window restricted target populations and compare the predicted risks with the observed outcome.

We will then plot the performances over time and highlight when the vaccinations became available and when different strains occurred.

# How to get involved
Send an email to the study coordinator Egill Fridgeirsson (e.fridgeirsson@erasmusmc.nl) or open an issue on the [study github](https://github.com/ohdsi-studies/PandemicPrediction). 
  