# Pilot log: COMPAS (Syaza & Dalilah)
Run by (name not set) (lead), 2026-12-09. Protocol status: **DRAFT: confirm and freeze on Dec 11**. Protocol fingerprint `5338ed8442d1cad5`.

## Pilot cases (fixed rule: evenly spaced percentiles of predicted risk among people M0 predicts as class 1)
| case_id | percentile | age | priors_count | juv_fel_count | juv_misd_count | juv_other_count | sex | race | c_charge_degree | p_recid | true_outcome |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 10007 | 10 | 20 | 0 | 0 | 0 | 0 | Male | African-American | F | 0.521 | 0 |
| 8247 | 19 | 23 | 1 | 0 | 0 | 0 | Male | African-American | F | 0.546 | 0 |
| 1239 | 28 | 33 | 5 | 0 | 0 | 0 | Male | African-American | M | 0.578 | 1 |
| 9155 | 37 | 20 | 1 | 1 | 0 | 0 | Male | Caucasian | F | 0.612 | 1 |
| 173 | 46 | 33 | 5 | 0 | 0 | 0 | Male | African-American | F | 0.65 | 1 |
| 10930 | 54 | 29 | 7 | 0 | 2 | 0 | Male | African-American | F | 0.69 | 1 |
| 6044 | 63 | 19 | 3 | 0 | 0 | 0 | Male | African-American | F | 0.724 | 1 |
| 4453 | 72 | 30 | 7 | 0 | 1 | 0 | Male | African-American | F | 0.756 | 1 |
| 10674 | 81 | 32 | 9 | 2 | 1 | 0 | Male | African-American | F | 0.79 | 0 |
| 9452 | 90 | 28 | 12 | 0 | 0 | 1 | Male | African-American | M | 0.831 | 1 |

## Funnel per case and condition (counts of CF candidates, not cases)
| case_id | condition | status | requested | returned | reaches_target | differs_from_original | constraints_ok | meets_all | duplicates_removed | unique_valid | outcome | runtime_s |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 10007 | basic | ok | 5 | 5 | 5 | 5 | 5 | 5 | 0 | 5 | ok | 0.182 |
| 10007 | strict | ok | 5 | 2 | 2 | 2 | 2 | 2 | 0 | 2 | fewer_than_requested | 0.155 |
| 8247 | basic | ok | 5 | 5 | 5 | 5 | 5 | 5 | 0 | 5 | ok | 0.192 |
| 8247 | strict | ok | 5 | 2 | 2 | 2 | 2 | 2 | 0 | 2 | fewer_than_requested | 0.148 |
| 1239 | basic | ok | 5 | 5 | 5 | 5 | 5 | 5 | 0 | 5 | ok | 0.186 |
| 1239 | strict | no_cf_returned | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | no_valid_candidate | 0.117 |
| 9155 | basic | ok | 5 | 5 | 5 | 5 | 5 | 5 | 0 | 5 | ok | 0.194 |
| 9155 | strict | no_cf_returned | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | no_valid_candidate | 0.147 |
| 173 | basic | ok | 5 | 5 | 5 | 5 | 5 | 5 | 0 | 5 | ok | 0.269 |
| 173 | strict | no_cf_returned | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | no_valid_candidate | 0.16 |
| 10930 | basic | ok | 5 | 5 | 5 | 5 | 5 | 5 | 0 | 5 | ok | 0.273 |
| 10930 | strict | no_cf_returned | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | no_valid_candidate | 0.129 |
| 6044 | basic | ok | 5 | 5 | 5 | 5 | 5 | 5 | 0 | 5 | ok | 0.179 |
| 6044 | strict | no_cf_returned | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | no_valid_candidate | 0.103 |
| 4453 | basic | ok | 5 | 5 | 5 | 5 | 5 | 5 | 0 | 5 | ok | 0.186 |
| 4453 | strict | no_cf_returned | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | no_valid_candidate | 0.112 |
| 10674 | basic | ok | 5 | 5 | 5 | 5 | 5 | 5 | 0 | 5 | ok | 0.183 |
| 10674 | strict | no_cf_returned | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | no_valid_candidate | 0.115 |
| 9452 | basic | ok | 5 | 5 | 5 | 5 | 5 | 5 | 0 | 5 | ok | 0.189 |
| 9452 | strict | no_cf_returned | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | no_valid_candidate | 0.128 |

## Failure types per condition
| condition | fewer_than_requested | no_valid_candidate | ok |
|---|---|---|---|
| basic | 0 | 0 | 10 |
| strict | 2 | 8 | 0 |

## Search-space audit (none found vs none exists within the specified search space)
| case_id | condition | dice_unique_valid | space_size | space_valid_points | space_lowest_P | verdict |
|---|---|---|---|---|---|---|
| 10007 | basic | 5 | 60192 | 304 | 0.1013 | found |
| 10007 | strict | 2 | 76 | 2 | 0.4102 | found |
| 8247 | basic | 5 | 60192 | 363 | 0.0921 | found |
| 8247 | strict | 2 | 74 | 2 | 0.4322 | found |
| 1239 | basic | 5 | 60192 | 609 | 0.0603 | found |
| 1239 | strict | 0 | 66 | 0 | 0.578 | none_exists |
| 9155 | basic | 5 | 60192 | 376 | 0.0974 | found |
| 9155 | strict | 0 | 74 | 0 | 0.5316 | none_exists |
| 173 | basic | 5 | 60192 | 609 | 0.0603 | found |
| 173 | strict | 0 | 66 | 0 | 0.578 | none_exists |
| 10930 | basic | 5 | 60192 | 494 | 0.0732 | found |
| 10930 | strict | 0 | 62 | 0 | 0.6228 | none_exists |
| 6044 | basic | 5 | 60192 | 287 | 0.1045 | found |
| 6044 | strict | 0 | 70 | 0 | 0.615 | none_exists |
| 4453 | basic | 5 | 60192 | 523 | 0.0697 | found |
| 4453 | strict | 0 | 62 | 0 | 0.7013 | none_exists |
| 10674 | basic | 5 | 60192 | 583 | 0.0633 | found |
| 10674 | strict | 0 | 58 | 0 | 0.7388 | none_exists |
| 9452 | basic | 5 | 60192 | 471 | 0.0768 | found |
| 9452 | strict | 0 | 52 | 0 | 0.8314 | none_exists |

## Pilot QA per condition
| condition | cases | cases_with_>=1_valid | generation_success_rate | CFs_requested | CFs_returned | unique_valid_CFs | duplicates_removed | cases_no_valid_CF | ...none exists in space | ...DiCE search miss | execution_errors | valid_CFs_with_extreme_value | share_extreme | runtime_mean_s | runtime_max_s | runtime_total_s |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| basic | 10 | 10 | 1 | 50 | 50 | 50 | 0 | 0 | 0 | 0 | 0 | 45 | 0.9 | 0.203 | 0.273 | 2.03 |
| strict | 10 | 2 | 0.2 | 50 | 4 | 4 | 0 | 8 | 8 | 0 | 0 | 0 | 0 | 0.131 | 0.16 | 1.31 |

## Model roles
| model | role | seed | epochs | f1 | accuracy | roc_auc | test_preds_differing_from_M0 | prediction_fingerprint |
|---|---|---|---|---|---|---|---|---|
| M0 | generator | 42 | 21 | 0.6078 | 0.6834 | 0.7357 | 0 | c95fdd9a96da |
| S1 | selection | 1 | 34 | 0.6081 | 0.6931 | 0.7373 | 78 | b2d33e6e5299 |
| S2 | selection | 2 | 34 | 0.6599 | 0.7028 | 0.7379 | 108 | 2997ae9bdd35 |
| S3 | selection | 3 | 57 | 0.6551 | 0.6931 | 0.7336 | 130 | b3ee91adde72 |
| E1 | heldout | 101 | 23 | 0.623 | 0.6972 | 0.7321 | 57 | 7ecbc2a1c920 |
| E2 | heldout | 102 | 27 | 0.6503 | 0.7004 | 0.7368 | 87 | 517729c36b15 |
| E3 | heldout | 103 | 28 | 0.6286 | 0.6891 | 0.735 | 73 | 420a7348c024 |
| E4 | heldout | 104 | 36 | 0.6576 | 0.6931 | 0.7381 | 136 | fdf53fd386a8 |
| E5 | heldout | 105 | 18 | 0.6082 | 0.6745 | 0.7214 | 87 | 3dfe9f5a8d11 |

## Selection picks (professor's columns first)
| case_id | condition | requested | valid_unique | min_change_id | robustness_pick_id | failure_type | runtime_seconds | pool_size | single_candidate | same_pick |
|---|---|---|---|---|---|---|---|---|---|---|
| 10007 | basic | 5 | 5 | 1 | 3 | none | 0.182 | 5 | False | 0 |
| 10007 | strict | 5 | 2 | 0 | 0 | fewer_than_requested | 0.155 | 2 | False | 1 |
| 8247 | basic | 5 | 5 | 1 | 2 | none | 0.192 | 5 | False | 0 |
| 8247 | strict | 5 | 2 | 0 | 0 | fewer_than_requested | 0.148 | 2 | False | 1 |
| 1239 | basic | 5 | 5 | 0 | 4 | none | 0.186 | 5 | False | 0 |
| 1239 | strict | 5 | 0 |  |  | no_valid_candidate | 0.117 | 0 | False |  |
| 9155 | basic | 5 | 5 | 4 | 0 | none | 0.194 | 5 | False | 0 |
| 9155 | strict | 5 | 0 |  |  | no_valid_candidate | 0.147 | 0 | False |  |
| 173 | basic | 5 | 5 | 2 | 3 | none | 0.269 | 5 | False | 0 |
| 173 | strict | 5 | 0 |  |  | no_valid_candidate | 0.16 | 0 | False |  |
| 10930 | basic | 5 | 5 | 4 | 3 | none | 0.273 | 5 | False | 0 |
| 10930 | strict | 5 | 0 |  |  | no_valid_candidate | 0.129 | 0 | False |  |
| 6044 | basic | 5 | 5 | 4 | 0 | none | 0.179 | 5 | False | 0 |
| 6044 | strict | 5 | 0 |  |  | no_valid_candidate | 0.103 | 0 | False |  |
| 4453 | basic | 5 | 5 | 0 | 2 | none | 0.186 | 5 | False | 0 |
| 4453 | strict | 5 | 0 |  |  | no_valid_candidate | 0.112 | 0 | False |  |
| 10674 | basic | 5 | 5 | 3 | 0 | none | 0.183 | 5 | False | 0 |
| 10674 | strict | 5 | 0 |  |  | no_valid_candidate | 0.115 | 0 | False |  |
| 9452 | basic | 5 | 5 | 2 | 4 | none | 0.189 | 5 | False | 0 |
| 9452 | strict | 5 | 0 |  |  | no_valid_candidate | 0.128 | 0 | False |  |

## Open decisions raised by the pilot
| id | decision | evidence | options |
|---|---|---|---|
| 1 | Keep the strict condition as defined? | strict: valid CF found in 2/10 cases; none exists in the specified space in 8/10; DiCE search miss in 0/10 | (a) keep and report the failure rate as a result, (b) relax it, (c) add a middle condition |
| 2 | Number of CFs requested per case in the main run | pools with >=2 candidates: basic 10/10, strict 2/10 (requested 5); duplicates removed in the pilot: 0 | keep 5, or raise it so the two rules have a bigger pool to choose from |
| 3 | Plausibility of CF values (extreme-value flag) | basic: 45 of 50 valid CFs raise a numeric feature above the training 95th percentile | (a) keep as is and state 'explains the model, not advice', (b) cap values at a training percentile through DiCE `permitted_range` |
| 4 | Meaning of 'minimum-change' | DiCE's best CF is 8.60 distance units above the best that exists in the space (mean over 12 runs) | define it as minimum within DiCE's pool (as now), or compare with the exhaustive optimum where the space is small |
| 5 | Do the two rules actually differ? | both rules picked the same CF in basic 0/10 and strict 2/2 pools with >=2 candidates | if they almost always agree the comparison has little to show; if they differ the held-out test is meaningful |
| 6 | Size of the main experiment | mean 0.167 s per DiCE call, so even hundreds of cases per condition cost minutes | the professor's notes mention 30 eligible queries; runtime would allow more |
| 7 | What 'robust' can claim | S1-S3 and E1-E5 differ only by training seed (same data, split, architecture) | state clearly that this is robustness to retraining noise, not to future data changes |