
# 🧠 Understanding the Mental and Emotional Wellbeing of the Elderly in Bangladesh: A Machine Learning Approach to Predict Geriatric Depression and Social Isolation

<p align="center">
  <img src="https://img.shields.io/badge/Research-Machine%20Learning-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Domain-Healthcare%20%7C%20Mental%20Wellbeing-purple?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Conference-ICRPSET%202026-success?style=for-the-badge" />
</p>

---

## 🏆 Conference Recognition

<p align="center">
  <img src="https://img.shields.io/badge/ICRPSET-2026-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Status-Accepted%20for%20Presentation-success?style=for-the-badge" />
  <img src="https://img.shields.io/badge/IEEE-Technical%20Co--Sponsored-00629B?style=for-the-badge&logo=ieee&logoColor=white" />
</p>

**Accepted for Presentation at ICRPSET 2026**

I am pleased to share that this research paper has been **accepted for presentation** at the *International Conference on Recent Progresses in Science, Engineering and Technology (ICRPSET 2026)*, organized by the Faculty of Engineering, University of Rajshahi, Bangladesh.

The conference is technically co-sponsored by the **IEEE Bangladesh Section**.

| Conference Information | Details |
|---|---|
| Conference | ICRPSET 2026 |
| Organizer | Faculty of Engineering, University of Rajshahi |
| Technical Co-Sponsor | IEEE Bangladesh Section |
| Conference Date | 8–9 December 2026 |
| Recognition | Accepted for Presentation |
| Conference Website | [ICRPSET 2026](https://csa.ru.ac.bd/icrpset/2026/) |

This acceptance marks an important milestone in my research journey and motivates me to continue contributing to machine learning research and socially impactful technology.

---

## 👥 Authors

1. **Sohi Bilkis Binte Yer** — Daffodil International University
2. **Most. Sumaiya Akter Sithi** — Daffodil International University
3. **Md Abir Ahmed Porosh** — Daffodil International University
4. **Md. Nahin Munkar** — University of Chittagong

---

## 📖 About the Research

This research explores the use of machine learning to estimate psychosocial distress among elderly people in Bangladesh, focusing on factors associated with geriatric depression and social isolation.

The study uses survey data from **3,289 community-dwelling adults aged 60 and above**. It introduces a Geriatric Psychosocial Distress Score (GPDS), combining indicators of sadness, perceived loneliness, and the absence of a confidant to identify individuals with higher psychosocial distress.

The research investigates whether demographic, household, and intergenerational communication factors can help estimate psychosocial distress through machine learning techniques.

**Note:** The predicted outcome represents a screening-style psychosocial distress proxy, not a clinical diagnosis of depression.

---

## 🎯 Research Objectives

- Explore the mental and emotional wellbeing of elderly people in Bangladesh.
- Identify factors associated with geriatric psychosocial distress.
- Develop a survey-based approach to estimate high-risk psychosocial distress.
- Compare the predictive performance of multiple machine learning classifiers.
- Evaluate model reliability, calibration, and generalization across respondent groups.

---

## 📊 Dataset Overview

This study is based on an **original, self-collected survey dataset** gathered from 3,289 community-dwelling adults aged 60 and above in Bangladesh.

The data were collected directly by the research team using Google Forms and printed questionnaires. The bilingual questionnaire consisted of 11 closed-response items covering demographic, household, social, and psychosocial factors.

| Attribute | Description |
|---|---|
| Dataset Type | Original, Self-Collected Survey Data |
| Total Responses | 3,289 |
| Target Population | Adults aged 60 and above |
| Data Collection | Google Forms and Printed Questionnaires |
| Questionnaire | 11 Bilingual Closed-Response Items |
| Predictors | 8 Selected Variables |
| Outcome | Geriatric Psychosocial Distress Score (GPDS) |
| High-Risk Prevalence | 54.33% |

### Dataset Availability

The dataset collected by the research team is included in this repository to support research transparency and reproducibility.

**Note:** The dataset represents a convenience/network-based sample and should not be interpreted as nationally representative data.
---

## ⚙️ Methodology

The research follows a structured machine learning workflow:

1. **Data Collection:** Gathered survey responses from elderly individuals in Bangladesh.
2. **Preprocessing:** Cleaned and prepared survey responses for analysis.
3. **Outcome Construction:** Developed the GPDS using sadness, loneliness, and absence of a confidant.
4. **Feature Selection:** Excluded the outcome components from predictors to prevent direct target leakage.
5. **Model Development:** Implemented and compared six machine learning classifiers.
6. **Model Evaluation:** Applied repeated stratified cross-validation, pattern-grouped validation, and held-out testing.
7. **Interpretation:** Analyzed predictive performance, calibration, and factors associated with higher distress.
<img width="523" height="371" alt="image" src="https://github.com/user-attachments/assets/9594f4f3-71b9-4de9-b3b8-15ef4c60e5c2" />

---

## 🤖 Machine Learning Models

Six machine learning classifiers were implemented and compared:

- Logistic Regression
- Random Forest
- Naive Bayes
- Gradient Boosting
- Extra Trees
- Linear Support Vector Machine (SVM)

---

## 📈 Key Research Findings

- **Logistic Regression** achieved the best overall cross-validated ROC-AUC of **0.915**.
- The model achieved a balanced accuracy of **0.843** and an accuracy of **0.841**.
- The held-out test set achieved a ROC-AUC of **0.916** (95% CI: 0.894–0.935).
- Perceiving that younger family members are too busy to listen was the strongest associated factor, with an adjusted odds ratio of **35.74**.
- The study found no statistically distinguishable performance advantage of the more flexible algorithms over Logistic Regression.

---

## 🔬 Future Research Directions

- Clinical validation using recognized geriatric depression assessment tools.
- Geographic external validation using data from different regions.
- Prospective follow-up studies to examine temporal relationships.
- Extending the survey with additional health, functional, and socioeconomic factors.
- Exploring practical applications for community-based elderly wellbeing screening.

---

## ⚠️ Research Limitations

- The outcome is a survey-based psychosocial distress proxy, not a clinically validated depression diagnosis.
- The study uses a convenience/network-based sample, which may limit generalizability.
- Further validation with clinically recognized assessment tools and geographically diverse populations is needed.

---

## 📌 Acknowledgment

This research was conducted as a collaborative academic research project. We acknowledge the contributions of all authors and the individuals who participated in the survey.

<p align="center">
  <b>Research | Machine Learning | Healthcare AI | Elderly Wellbeing</b>
</p>
