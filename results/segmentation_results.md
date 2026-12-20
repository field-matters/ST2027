# Segmentation results

We display the ranking of the *main* submissions for the output segmentation.  
We use the **morpheme-level F1-score** to evaluate performance. Full results with more metrics are in the same folder.

## `existing_set`

| Team | Submission ID | Average F1 | Lezgian | Nyangbo | Hokkaido Ainu | Gitxsan | Natügu |
|---|---|---|---|---|---|---|---|
| **sztaki-hlt** | 1098037 | **0.883** | **0.850** | 0.964 | 0.970 | 0.675 | 0.957 |
| baseline | 1081679 | 0.857 | 0.808 | 0.965 | 0.966 | 0.606 | 0.938 |
| lost_in_segmentation | 1099628 | 0.854 | 0.744 | **0.967** | **0.972** | 0.661 | 0.926 |
| jeetu_sk | 1084285 | 0.852 | 0.808 | 0.965 | 0.948 | 0.606 | 0.933 |
| alidar | 1099407 | 0.819 | 0.844 | 0.959 | 0.507 | **0.822** | **0.963** |
| tsedi | 1101466 | 0.810 | 0.776 | 0.914 | 0.912 | 0.613 | 0.837 |
| dummy | 1081691 | 0.420 | 0.439 | 0.415 | 0.412 | 0.332 | 0.503 |

## `new_set`

| Team | Submission ID | Average F1 | Even | Japhug | Mukri Kurdish | Amis | Tsou |
|---|---|---|---|---|---|---|---|
| **lost_in_segmentation** | 1099476 | **0.869** | 0.693 | 0.975 | 0.862 | 0.897 | 0.916 |
| sztaki-hlt | 1098041 | 0.857 | 0.581 | **0.980** | **0.880** | **0.899** | **0.947** |
| sethjsa | 1101128 | 0.809 | **0.767** | 0.961 | 0.683 | 0.817 | 0.816 |
| jeetu_sk | 1084287 | 0.736 | 0.471 | 0.897 | 0.593 | 0.803 | 0.917 |
| baseline | 1081685 | 0.715 | 0.632 | 0.971 | 0.483 | 0.752 | 0.738 |
| tsedi | 1101475 | 0.709 | 0.502 | 0.878 | 0.591 | 0.744 | 0.832 |
| dummy | 1081692 | 0.531 | 0.209 | 0.578 | 0.365 | 0.670 | 0.832 |

## `surprise`

| Team | Submission ID | Average F1 | Shughni | Sakha |
|---|---|---|---|---|
| **lost_in_segmentation** | 1099474 | **0.787** | **0.812** | **0.762** |
| sztaki-hlt | 1094650 | 0.780 | 0.801 | 0.760 |
| jeetu_sk | 1099779 | 0.561 | 0.600 | 0.522 |
| dummy | 1088140 | 0.332 | 0.413 | 0.252 |

