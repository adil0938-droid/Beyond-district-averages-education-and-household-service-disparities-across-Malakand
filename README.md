# Malakand Division disparities — revision 1 analysis package

## Inputs
- PakPC2023 RData files (public redistribution of PBS Census 2023 tables): https://github.com/MYaseen208/PakPC2023 (folder `data/`)
- `SDF_Stage6_Final_Audit_v2.xlsx` (authors' audited district counts, used as a check)
- `pslm_supplementary_long.csv` (weighted PSLM 2019-20 outputs from `SDF_PSLM_Supplementary_Analysis.py`, unchanged)
- Stage 14 `Table_S1.csv` (rural-urban) and `maternal_denominator_sensitivity.csv`

## Run (Python 3 with pandas, numpy, scipy, openpyxl, pyreadr, matplotlib)
    python code/revised_analysis.py --census-dir <PakPC2023/data> --audit SDF_Stage6_Final_Audit_v2.xlsx --pslm-long pslm_supplementary_long.csv --out outputs
    python code/figures.py outputs
    python code/export_tables.py outputs <PakPC2023/data> Table_S1.csv maternal_denominator_sensitivity.csv
    node code/build_manuscript.js outputs Revised_Manuscript.docx Supplementary_Material.docx   # requires npm package docx

## Checks
`outputs/qa_revised.json`: 165 reconciliation checks (national and KP totals vs PBS published tables;
district counts vs audited workbook; Table 13B vs Table 4 denominators; tehsil vs district water rows, tolerance 0.5%). All pass.

## Key outputs
district_benchmark_indicators.csv, tehsil_indicators.csv, kp_all_districts_indicators.csv, kp_rank_worst_is_1.csv,
inequality_measures.csv, robustness_classification.csv, deprivation_ratio_vs_kp.csv, pslm_with_ci.csv, Table_*.csv, tables.json
