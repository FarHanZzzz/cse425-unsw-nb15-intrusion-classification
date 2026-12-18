# CSE425 UNSW-NB15 Intrusion Classification

Can 10 flow features separate normal traffic from 4 attack types, and which model makes the safer mistake?

This is my CSE425 project at Independent University, Bangladesh.

## Task

Five-class network intrusion classification on UNSW-NB15.

Classes: Normal, Generic, Exploits, Fuzzers, Reconnaissance.

Only 10 input features: `sttl`, `sbytes`, `dbytes`, `smean`, `ct_state_ttl`, `ct_dst_sport_ltm`, `ct_srv_dst`, `ct_dst_src_ltm`, `service`, `proto`.

Retained data: 158,068 train flows and 76,561 test flows.

## Models

Three traditional model categories:

1. Histogram gradient boosting, tree based
2. Multinomial logistic regression, linear
3. Categorical naive Bayes, probabilistic

Ensemble: weighted soft vote, 0.70 boosting + 0.20 logistic regression + 0.10 naive Bayes.

Extra model: feature-token Transformer, separate from the vote.

Validation kept identical 10-feature patterns on one side, so repeated patterns could not leak across fit and validation.

## Results

| Model | Accuracy | Macro precision | Macro recall | Macro F1 | Macro ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Histogram gradient boosting | 80.79 | 76.52 | 81.94 | 77.20 | 97.07 |
| Logistic regression | 80.68 | 77.48 | 80.55 | 77.19 | 96.77 |
| Categorical naive Bayes | 70.06 | 72.03 | 77.76 | 69.92 | 94.34 |
| Weighted soft vote | 80.11 | 77.82 | 82.17 | 77.56 | 96.99 |
| Feature-token Transformer | 81.72 | 77.56 | 80.79 | 77.56 | 96.75 |

## Main finding

Transformer got the most answers right overall.

Soft vote recovered more examples from the average class and caught more real Fuzzers.

Both reached 77.56 macro F1, but they made different mistakes.

Normal traffic mislabelled as Fuzzers: soft vote 10,480, Transformer 7,956.

Real Fuzzers caught: soft vote 4,047 of 6,062, Transformer 3,423 of 6,062.

So best accuracy and best attack catching were not the same model.

## Files

- `notebook/CSE425_UNSW_NB15_Intrusion_Classification.ipynb`, full executed notebook
- `paper/Short_Report_CSE425.pdf`, IEEE-style short report
- `results/metrics.csv`, main test metrics

## Honest limits

This is a five-class result, not the full ten-class UNSW-NB15 task.

Generic was easy, F1 above 98 under every model. Fuzzers stayed hard, F1 below 40 under every model.

Explanation used Shapley attributions and permutation shuffling. That shows model sensitivity, not proof of cause.

## Author

Farhan Sadeque, CSE undergraduate at IUB, Environmental Science minor.
