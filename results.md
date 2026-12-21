# Results of the Shared Task

Below are the main results from the Shared Task.  
We report the glossing performance with three metrics (**MER**, morpheme accuracy, and word accuracy).  
The scores are displayed per track, with an averaged MER (the main metric for the ranking) across all languages in that track. 

We report detailed *glossing* results with more metrics and all submissions in the [`results`](results/) folder (CSV files).  
We also evaluated [*segmentation* results](results/segmentation_results.md) using morpheme-level F1-score for participants who opted in. Results with further metrics are also reported in the CSV files.


## Team names
Below is a table with the team name on CodaBench and its official name.  
We use the official team name in the Markdown files, while we keep the CodaBench names in the CSV files.

| CodaBench name | Official team name |
|---|---|
| alidar | alidar |
| francisco | Agnuxo |
| glosofidi | glosofidi |
| hsiaosuan | hsiaosuan |
| interlinea | Interlinea |
| jeetu_sk | GLORIA |
| lingdoc | lingdoc |
| lost_in_segmentation | Lost in Segmentation |
| lysand_ | lysand_ |
| malper | malper |
| sethjsa | UvA-IGT |
| sztaki-hlt | SZTAKI-HLT |
| tsedi | IGT@TUMHNN |
| xenolinguist | Xenolinguist |


## `existing_set`

| Team | Submission ID | Average MER | Lezgian | Nyangbo | Hokkaido Ainu | Gitxsan | Natügu |
|---|---|---|---|---|---|---|---|
| **alidar** | 1099407 | **0.158** | **0.196** | 0.161 | 0.073 | **0.277** | **0.082** |
| hsiaosuan | 1093832 | 0.167 | 0.227 | 0.154 | **0.065** | 0.284 | 0.104 |
| malper | 1083511 | 0.201 | 0.225 | 0.157 | 0.076 | 0.452 | 0.095 |
| Lost in Segmentation | 1099628 | 0.205 | 0.271 | 0.153 | 0.071 | 0.428 | 0.102 |
| Interlinea | 1086750 | 0.210 | 0.256 | 0.124 | 0.100 | 0.471 | 0.099 |
| SZTAKI-HLT | 1098037 | 0.220 | 0.278 | 0.173 | 0.080 | 0.464 | 0.103 |
| GLORIA | 1084285 | 0.250 | 0.289 | 0.198 | 0.115 | 0.536 | 0.110 |
| lingdoc | 1097456 | 0.255 | 0.341 | **0.112** | 0.079 | 0.578 | 0.164 |
| lysand_ | 1086697 | 0.255 | 0.304 | 0.202 | 0.095 | 0.544 | 0.129 |
| baseline | 1081679 | 0.288 | 0.369 | 0.236 | 0.094 | 0.593 | 0.144 |
| IGT@TUMHNN | 1101466 | 0.371 | 0.359 | 0.485 | 0.192 | 0.581 | 0.240 |
| glosofidi | 1098452 | 0.381 | 0.319 | 0.327 | 0.370 | 0.648 | 0.243 |
| Agnuxo | 1098543 | 0.523 | 0.375 | 0.264 | 0.910 | 0.726 | 0.338 |
| dummy | 1081691 | 0.967 | 0.962 | 1.000 | 0.980 | 0.940 | 0.950 |

## `new_set`

| Team | Submission ID | Average MER | Even | Japhug | Mukri Kurdish | Amis | Tsou |
|---|---|---|---|---|---|---|---|
| **hsiaosuan** | 1093839 | **0.271** | **0.341** | **0.180** | **0.322** | **0.240** | 0.272 |
| SZTAKI-HLT | 1098041 | 0.348 | 0.565 | 0.188 | 0.415 | 0.273 | 0.298 |
| Lost in Segmentation | 1099476 | 0.372 | 0.485 | 0.202 | 0.495 | 0.302 | 0.377 |
| lingdoc | 1098390 | 0.373 | 0.497 | 0.211 | 0.625 | 0.265 | **0.265** |
| Xenolinguist | 1099238 | 0.397 | 0.598 | 0.245 | 0.420 | 0.385 | 0.338 |
| malper | 1096075 | 0.464 | 0.704 | 0.248 | 0.577 | 0.400 | 0.388 |
| UvA-IGT | 1101128 | 0.468 | 0.570 | 0.227 | 0.661 | 0.390 | 0.493 |
| Interlinea | 1086792 | 0.478 | 0.644 | 0.204 | 0.712 | 0.440 | 0.388 |
| GLORIA | 1084287 | 0.502 | 0.673 | 0.271 | 0.688 | 0.471 | 0.408 |
| lysand_ | 1101195 | 0.622 | 0.765 | 0.251 | 0.766 | 0.632 | 0.696 |
| baseline | 1081685 | 0.683 | 0.707 | 0.216 | 0.747 | 0.788 | 0.960 |
| Agnuxo | 1098601 | 0.690 | 0.961 | 0.383 | 0.930 | 0.647 | 0.530 |
| IGT@TUMHNN | 1101475 | 0.724 | 0.717 | 0.357 | 0.744 | 0.869 | 0.936 |
| glosofidi | 1099194 | 0.826 | 0.946 | 0.346 | 0.963 | 0.937 | 0.935 |
| dummy | 1081692 | 0.963 | 0.913 | 0.988 | 0.968 | 0.962 | 0.982 |

## `surprise`

| Team | Submission ID | Average MER | Shughni | Sakha |
|---|---|---|---|---|
| **Lost in Segmentation** | 1099474 | **0.386** | 0.384 | 0.388 |
| hsiaosuan | 1093830 | 0.421 | 0.466 | **0.376** |
| lingdoc | 1097479 | 0.425 | **0.287** | 0.562 |
| SZTAKI-HLT | 1094650 | 0.481 | 0.463 | 0.499 |
| glosofidi | 1101312 | 0.578 | 0.441 | 0.714 |
| malper | 1096084 | 0.578 | 0.693 | 0.464 |
| GLORIA | 1099779 | 0.734 | 0.725 | 0.742 |
| Interlinea | 1099697 | 0.771 | 0.772 | 0.770 |
| lysand_ | 1095635 | 0.822 | 0.862 | 0.782 |
| dummy | 1088140 | 0.979 | 1.000 | 0.959 |
