# PHQ-9: Physical Activity Readiness Questionnaire

## About the PHQ-9

The PHQ-9, which stands for "Patient Health Questionnaire-9," is a self-administered clinical instrument for assessing the presence and severity of depression. It consists of 9 questions that are directly based on the nine diagnostic criteria for major depressive disorder in the DSM-IV (Diagnostic and Statistical Manual of Mental Disorders, Fourth Edition).

The PHQ-9 is widely used in primary care and mental health settings to screen for depression and to monitor treatment response. 

## Integration Notes

**Age Requirement**: ≥18 years old

**Disclaimer**: Required

**Expected completion time**
- Paginated: 2-3 minutes
- Scroll layout: 2 minutes

**Data validation and errors**: [OHS guidelines](https://developers.google.com/open-health-stack/design/data-capture-guideline#data_validation_and_errors) 

**Screen Transition**: [M3 Forward and backward](https://m3.material.io/styles/motion/transitions/transition-patterns#df9c7d76-1454-47f3-ad1c-268a31f58bad)

**Layout**

- **Reference**: [OHS Long scroll & paginated layout](https://developers.google.com/open-health-stack/design/data-capture-guideline#long_scroll_paginated_layout)
- **Initial screening**: **Paginated** as it slows down entry and allows them to focus on the question.
- **Follow-up screenings**: **Long scroll** as familiarity has been established.

## Scoring breakdown

**Scoring**

Respondents are asked to indicate how often they have been bothered by each symptom over the past two weeks on a 4-point Likert scale:

- Not at all: 0
- Several days: 1
- More than half of the 2-week period: 2
- Nearly every day: 3

**Risk Categorization**

The total score ranges from 0 to 27, with higher scores indicating more severe depression.

- 0-4: No to minimal depression
- 5-9: Mild depression
- 10-14: Moderate depression
- 15-19: Moderately severe depression
- 20-27: Severe depression

## Research

1. "[Accuracy of Patient Health Questionnaire-9 (PHQ-9) for screening to detect major depression: individual participant data meta-analysis](https://www.bmj.com/content/365/bmj.l147)" published in The BMJ. This paper discusses the accuracy of the PHQ-9 for screening to detect major depression.

2. "[Use of the Patient Health Questionnaire (PHQ-9) in Practice](https://journals.sagepub.com/doi/pdf/10.1177/1049732320924625)". This paper analyzes the use of the PHQ-9 in diagnosing and determining the severity of depression.

3. "[Patient Health Questionnaire-9 (PHQ-9)](https://link.springer.com/referenceworkentry/10.1007/978-3-030-77644-2_63-1)" on SpringerLink. This paper validates the PHQ-9 in two large-scale studies involving samples of 3,000 adult patients from 9 primary care clinics and another 3,000 adults from 7 obstetrics-gynecology clinics.

4. "[The Patient Health Questionnaire (PHQ-9) - Overview](https://coepes.nih.gov/sites/default/files/2020-12/PHQ-9%20depression%20scale.pdf)". This paper provides an overview of the PHQ-9, discussing its clinical utility, scoring, and psychometric properties.

5. "[PHQ-9: Patient Healthcare Questionnaire for Depression](https://www.verywellmind.com/phq-9-patient-healthcare-questionnaire-for-depression-4149685)" on Verywell Mind. This paper discusses the reliability, consistency, validity, and accuracy of the PHQ-9.

## Version of the PHQ

The PHQ comes in several versions, which vary in length and focus:

- PHQ-9: The 9-item depression module from the full PHQ, which is a tool used to diagnose and assess the severity of depression.

- PHQ-8: Similar to the PHQ-9 but without the item assessing suicidal ideation or self-harm, often used in situations where a response to this item would require immediate intervention that cannot be ensured (such as in large-scale surveys or research studies).

- PHQ-2: A shorter version with only 2 questions, focusing on the core symptoms of depression; it is often used as an initial screening tool for depression.

- GAD-7: Although technically a separate tool, the Generalized Anxiety Disorder 7-item scale is often paired with the PHQ instruments in clinical settings for the assessment of anxiety symptoms.

- PHQ-15: A 15-item scale that focuses on somatic symptoms, it is used to assess and monitor somatization severity.

- PHQ-SADS: A combination of the PHQ-9, GAD-7, and Panic Disorder modules, it is a broader screen for anxiety, depression, and panic disorders.

- PHQ: The full Patient Health Questionnaire, which includes modules for a variety of mental health conditions (mood disorders, anxiety disorders, alcohol problems, eating disorders, etc.).

## Benefits of PHQ-9 over other screening tools

The Patient Health Questionnaire-9 (PHQ-9) has several benefits that make it a popular choice over other depression screening tools:

1. **Brevity**: The PHQ-9 is concise, with only 9 questions, making it quick and straightforward for patients to complete and for clinicians to score.

2. **Ease of Use**: Its simplicity means it can be administered in a variety of settings including primary care, mental health clinics, and research studies, without requiring extensive training.

3. **Free Access**: Unlike some other screening tools that require purchasing rights or permission, the PHQ-9 is in the public domain and can be used freely in clinical practice.

4. **Diagnostic Tool**: The PHQ-9 is based directly on the DSM-IV criteria for major depressive disorder, making it not just a screening tool but also useful for provisional diagnosis when evaluated by a healthcare professional.

5. **Severity Measure**: The PHQ-9 scores each of the 9 DSM-IV criteria for depression, which allows it to gauge the severity of symptoms. This can aid in treatment planning and monitoring progress over time.

6. **Integration with Primary Care**: The PHQ-9 is designed to fit into the workflow of primary care settings, which often serve as the first point of contact for patients with depression.

7. **Cultural Adaptability**: The PHQ-9 has been validated in many different languages and cultural contexts, increasing its utility in diverse patient populations.

8. **Treatment Monitoring**: The PHQ-9 can be administered at regular intervals to monitor changes in symptom severity, which can be particularly useful for evaluating treatment response.

9. **Research Utility**: Its standardization and widespread use make it an excellent tool for research studies looking to quantify the severity of depression or the effectiveness of interventions.

While the PHQ-9 has these benefits, it's important to remember that no screening tool is perfect. The PHQ-9 should be used as part of a comprehensive assessment that includes clinical judgment and possibly additional testing if needed.
