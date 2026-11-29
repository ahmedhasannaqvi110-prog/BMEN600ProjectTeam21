# BMEN600ProjectTeam21
## Team 21
## Team Members Present: Sayna Abedi,Qurat Ul Ain Khalid, Sophia Trombetta, Ahmed Naqvi


###  Future Cognitive Impairment Risk Scale
### RQ: Can MRI-Based Imaging Combined with Specific Risk Factors Analysis Help Produce a Likelihood Scale That Accurately Identifies Individuals Who Will Develop Cognitive Impairment in the Future?”
### Dataset:
OASIS-3 Longitudinal Multimodal Neuroimaging, Clinical, and Cognitive Dataset for Normal Aging and Alzheimer’s Disease. This dataset contained 39 files and we used 6 of these files as listed below based on relevance to our research question.
### Access Instructions: 
The data set can be accessed with this link: https://sites.wustl.edu/oasisbrains/
To access OASIS-3 you have to make an account with your email and request access for the dataset. You must agree to the terms and fill out the data access form with all relevant information including your research aims. Within 2-3 business days a valid request will be approved.
The 6 files we used were as follows:

File 1: OASIS3_demographics.csv (Education, APOE ε4, sex, family history)

File 2: OASIS3_UDSb4_cdr.csv (CDR ratings (who was normal and who later declined), age at each visit)

File 3: OASIS3_Freesurfer_output.csv (Hippocampal volume and intracranial volume)

File 4: OASIS3_UDSa5_health_history.csv (Hypertension, depression, plus diabetes, cholesterol, stroke and smoking for screening)

File 5: OASIS3_UDSb1_physical_eval.csv (Blood pressure, BMI and hearing (screening only))

File 6: OASIS3_UDSb6_gds.csv (Depression score)
### Map of the Files: 
The code file contains:

  1. Future Cognitive Risk Scale: This file contains the HTML of our final results for our dataset analysis

  2. oasis3_future_risk_colab(6): This file contains the entire code and outputs. The entire code is broken down into sections (a total of 11 sections) and each section has the description of what it is looking to resolve and its expected output. All the relevant figures and tables in our output are clearly visible.
     1. Build the cohort (with 1.1 and 1.2)
        Loads the OASIS-3 files (demographics, CDR, health history, physical exam, GDS and FreeSurfer volumes).
        Picks each person's first cognitively normal MRI   with later follow-up and applies the exclusions. Summarizes the final cohort, and compares the 127 excluded people with the 782 analyzed.

    2. Cross-check against the official "always normal" list
        A data-quality check against OASIS-3's list of participants who stayed cognitively normal.
        Output: none of the 225 converters among the 909 eligible appear on that list.

    3. Compare models
        Cross-validated Cox models (n = 909, missing hypertension filled with the most common value). Tests whether whole-brain volume or hippocampal volume adds to age, education and hypertension.

    4. Screen other risk factors
        Adds each of 11 candidate factors to the core model one at a time.
        Output: HR, 95% CI and C-index gain for each factor.

    5. Build the points scale (with 5.1)
        Fits the final Cox model on the 782 and converts it into a 0–16 score with the Sullivan method (1 point = 5 years of age). 5.1 compares hypertension unadjusted, age-adjusted and in the full model.

    6. Cross-validated likelihood ratios (with 6.1)
        Uses 10-fold × 5 cross-validation on the 524 people with a known 5-year outcome (121 converted). Computes the LR for each tier, with 2,000-resample bootstrap CIs, plus the AUC and its CI. 6.1 plots observed conversion by tier over time.

    7. Score a patient
    Shows the valid input ranges, then scores an example patient.
    
    8. Sensitivity analysis (with 8.1)
    Re-runs the analysis without the 44 people who had a CDR above 0 before baseline. 8.1 looks up later clinician diagnoses among converters.

    9. Paired bootstrap
    Tests whether adding HV significantly improves the C-index (2,000 paired resamples).

    10. Calibration
    Compares cross-validated predicted 5-year risk with what actually happened.

    11. Data leakage checks
    Confirms that no test data or future information leaked into training. All checks PASS
  
    The figure file contains:
    
  1. Important Figures.pdf: This file contains all relevant figures that validate our final results

### Steps to run the current progress check: 
To run the current progress check, access and download the HTML of the future cognitive risk scale in the coding file and input relevant information to see how the cognitive risk score changes 
### Software: 
We used Google Collab to run the code, generate the figures and verify the validity of our output 

### AI Use: 
A literature search was performed using Scopus and Consensus, while Claude Code was utilized in developing our model. The retrieved articles were reviewed by the team, and relevant information was included accordingly. The Claude output was verified by rerunning the complete analysis independently in Google Colab, which confirmed that the code ran without errors and reproduced the same results. We also checked all variable definitions against the official OASIS-3 and NACC dictionaries to ensure our model used each variable as defined in the dataset.

### Author Contributions:
The team divided the work by area, with one or two leads and at least one reviewer for each part. Sophia led the writing of the Introduction and Motivation, with everyone else reviewing. Sophia and Sayna led the Dataset, Background and Research Gap, reviewed by Qurat Ul Ain and Ahmed. Qurat Ul Ain led the Proposed Methods and Evaluation and the figure, and Ahmed led the coding and data analysis; the rest of the team reviewed both. Sophia and Ahmed led the GitHub repository, and Sayna led the timeline, with the other members reviewing.







