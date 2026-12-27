# A warning system that saw its own answers

## What Maya can rely on

The two desks saw all 14,801 of the same labeled cases. The analyst reshaped records into two views, shuffled them, then trained on the local view and evaluated on the network view. Every evaluation row had a zero-distance twin in training. All feature vectors were distinct. A one-neighbour classifier therefore returned the right label every time, even if the features had little predictive value. Replaying the original cells yields 100% accuracy and F2 of 1.

## Rewind to the moment crews must move

The second leak was time. Across both partitions 16,489 latest snapshots fail the decision cutoff. Even an issue-time filter alone would admit 10,099 distinct transmissions that reached dispatch too late. Pressure can change at settlement. The replacement removes 620 retries, compares both clocks strictly before the hour in UTC, then takes the greatest issue time and latest receipt for ties. No per-column backfilling. All cases had an eligible snapshot. A regression test injects a revision received exactly at the bell.

A rolling average across adjacent records mixed airports and could include simultaneous decisions. It was removed. Early departures can be negative. Values below −120 are missing, as are negative counts and invalid fractions. The pipeline normalizes airport spelling and converts 4,396 kilometre readings to miles. The schedule was frozen the prior evening, so the next hour's scheduled count is available. No future actuals enter the feature set. Training-only imputation and scaling replace global preprocessing for nearest neighbours. Trees handle missing values directly.

## Diagnostic replay

January–August fit, September–October evaluation. These are diagnostic classifiers at 0.5, separate from the operational alert policy. The first row changes the split and feature construction relative to the original. Subsequent rows hold the split fixed.

| Change | Accuracy | Recall | F2 |
|---|---:|---:|---:|
| Latest transmissions, 1NN | .8831 | .4643 | .4805 |
| Enforce both clocks | .8388 | .4133 | .4074 |
| Clean units and missing values | .8395 | .4311 | .4225 |
| Replace 1NN with boosted trees | .9227 | .5051 | .5482 |

The drop after enforcing clocks measures how optimistic the late feed was in this replay. The cleaned tree model can learn nonlinear interactions between pressure and recent delays without assuming that minutes and carrier counts have comparable distances.

## Dispatch replay

Fit on preceding months, score the next month. April–June calibrate the initial floor by mean monthly F2. July–October are development validation. Previously completed months are assumed reconciled before retraining. The policy resets monthly, ordering simultaneous rows by airport. Each prefix of j cases allows at most floor(0.30 × j) alerts. A comparison against the top 30% of a completed month's scores would use future information.

A fixed 0.48 cutoff with the same cap achieved pooled F2 .5719 and recall .5348, using only 16.59% of hours. After seeing that underuse, I evaluated an adaptive floor on the same validation months. These are development results, not independent test estimates. Starting at 0.60, the policy lowers the threshold by .012 for each unused alert relative to a 28% pace, stopping at .04. The hard limit still applies. Pooled F2 rose to .5890, recall to .5971, and alert volume to 26.27%. Accuracy fell from 85.12% to 78.51%. More false alarms are the cost of recovering missed hours.

| Month | Recall | F2 | Share flagged |
|---|---:|---:|---:|
| July | .5176 | .5601 | 28.12% |
| August | .6084 | .6108 | 25.76% |
| September | .7128 | .5908 | 25.62% |
| October | .7451 | .6291 | 25.50% |

## The missed alert worth investigating

At LaGuardia on August 9 at 20:00 local, H001541 scored .9927. It was delayed. At decision 452, dispatch had already spent all 135 allowed alerts. Even a perfect classifier could not override the gate at that instant. The strict prefix cap is more conservative than a whole-month cap and can disadvantage later airports in a tie. A future experiment could reserve capacity for surges and compare misses by station.

The final fit uses all reconciled January–October cases. The exported 3,002 unique predictions include 373 November and 413 December alerts. They are operational decisions, not evidence of future accuracy.
