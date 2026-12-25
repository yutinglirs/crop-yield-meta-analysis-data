# Crop Yield Prediction Meta-Analysis

Supplementary data for a meta-analysis of remote sensing-based crop yield prediction. The workbook covers wheat, maize, soybean, and rice and contains 837 effect-size records from 77 publications.

[Download the Excel workbook](./data_article_crop.xlsx?raw=true) · [View the file on GitHub](./data_article_crop.xlsx)

## Workbook contents

| Worksheet | Contents |
| --- | --- |
| `Sheet1` | Bibliographic information for 77 source publications, including titles, publication years, and DOI links. |
| `Sheet2` | 837 effect-size records across 85 publication–crop groups, with information on crops, models, predictors, and evaluation methods. |

## Reading the data

- `effective_ID` identifies an individual effect-size record in `Sheet2`.
- `article_ID` identifies a publication in `Sheet1` and a publication–crop group in `Sheet2`.
- `RMSE (kg/ha)` is the root mean square error in kilograms per hectare. `RRMSE` is the relative root mean square error. `R_2` is the coefficient of determination.

## Citing the data

When using this workbook, cite this repository and identify the version or commit you downloaded. Use the DOI links in `Sheet1` to cite individual source publications.
