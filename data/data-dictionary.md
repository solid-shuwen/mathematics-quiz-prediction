# Data Dictionary

Dataset: [clean-data.csv](clean-data.csv)

Each row corresponds to one participant. There are 120 records and 13 columns. The questionnaire and quiz are provided as blank instruments in the [materials directory](../materials/).

| Column | Source | Definition and valid values | Role |
|---|---|---|---|
| `student_id` | Anonymous code on both sheets | Participant code (e.g., S001); not a name | Identifier; exclude from predictors |
| `practice_days` | Questionnaire A1 | Number of days of mathematics practice outside class in the preceding seven days; integer 0–7 | Predictor |
| `practice_minutes` | Questionnaire A2 | Usual minutes of mathematics practice on a practice day in the preceding seven days; integer 0–180; 0 if A1 = 0 | Predictor |
| `confidence` | Questionnaire B1 | Confidence in solving Grade 7 mathematics problems immediately before the quiz; integer 1–5 | Predictor |
| `review_frequency` | Questionnaire A3 | Frequency of reviewing mistakes during the preceding seven days when an opportunity arose; integer 1–5 | Predictor |
| `feedback_frequency` | Questionnaire A4 | Frequency of receiving feedback on mathematics work during the preceding seven days when doing mathematics work; integer 1–5 | Predictor |
| `q1_correct` | Quiz Q1 | 1 = correct; 0 = not correct | Quiz item; exclude from predictors |
| `q2_correct` | Quiz Q2 | 1 = correct; 0 = not correct | Quiz item; exclude from predictors |
| `q3_correct` | Quiz Q3 | 1 = correct; 0 = not correct | Quiz item; exclude from predictors |
| `q4_correct` | Quiz Q4 | 1 = correct; 0 = not correct | Quiz item; exclude from predictors |
| `q5_correct` | Quiz Q5 | 1 = correct; 0 = not correct | Quiz item; exclude from predictors |
| `quiz_score` | Derived from Q1–Q5 | Sum of the five correctness indicators; integer 0–5 | Derived score; exclude from predictors |
| `label` | Derived from quiz_score | 1 if quiz_score ≥ 4; 0 otherwise | Binary classification target |

## Response scales

Questionnaire A3 and A4: 1 = Never, 2 = Rarely, 3 = Sometimes, 4 = Often, 5 = Always. The questionnaire instructs participants to use 1 if they had no opportunity. Thus, the lowest response can also indicate no opportunity.

Questionnaire B1: 1 = Not at all, 2 = Slightly, 3 = Moderately, 4 = Very, 5 = Extremely.

## Derived fields and checks

- `quiz_score = q1_correct + q2_correct + q3_correct + q4_correct + q5_correct`.
- `label = 1` when `quiz_score >= 4`; otherwise `label = 0`.
- The supplied clean dataset contains no missing entries or duplicate participant codes.
- All supplied quiz scores and labels agree with their formulas.
- Label distribution: 65 positive (1), 55 negative (0).

For machine learning, use only the five questionnaire predictors. Fit any preprocessing transformations on training data only. Do not include participant identifiers, quiz-item indicators, quiz scores, or labels as input features.
