# Mathematics Quiz Prediction

Research data and supplementary materials for a study on the relationship between learning habits, mathematics confidence, and mathematics quiz performance among Grade 7 students.

## Repository contents

- [Clean dataset](data/clean-data.csv): 120 records (one record per participant), including five candidate predictors, five quiz-item correctness indicators, the total quiz score, and a binary outcome label.
- [Data dictionary](data/data-dictionary.md): variable definitions, questionnaire scales, and label construction.
- [Questionnaire](materials/questionnaire.pdf): blank mathematics learning habits and confidence questionnaire.
- [Mathematics quiz](materials/quiz.pdf): blank five-question assessment associated with the questionnaire.

The CSV and both PDFs are unchanged copies of the supplied research materials, with standardized filenames.

## Outcome and analysis

The quiz score is the number of correct answers (0–5). A score of 4 or 5 corresponds to label 1, while a score of 0–3 corresponds to label 0. The five questionnaire variables are the candidate predictors; participant codes, item-level quiz results, total quiz scores, and the outcome label are not predictor variables.

The dataset contains 65 records with label 1 and 55 with label 0. It includes coded participant identifiers rather than names or contact details.

## Data availability and use

The dataset and blank research instruments are shared for academic research and reproducibility. The project owner has confirmed permission for anonymous public release of the supplied data. Do not attempt to re-identify participants or link their records to identifying information. No additional reuse license is declared in this repository.

The analysis code, original completed questionnaires, and trained models are not included in this repository. The dataset and data dictionary support independent analysis; exact reproduction of the originally reported model results also requires the original implementation and split details.
