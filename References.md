# References

These sources support the case-study readings, prepared dataset, adapted starter code, and forecasting approach. Entries [1] and [2] are the two supplied supplemental readings; the remaining entries document data and methods, not additional required printed readings.

## Supplemental readings

[1] U.S. Environmental Protection Agency, "Particulate Matter (PM) Basics." [Online]. Available: https://www.epa.gov/pm-pollution/particulate-matter-pm-basics. [Accessed: Dec. 6, 2026].

Local copy: [01_EPA_PM_Basics.pdf](supplemental_materials/01_EPA_PM_Basics.pdf).

[2] R. J. Hyndman and G. Athanasopoulos, *Forecasting: Principles and Practice*, 3rd ed. Melbourne, Australia: OTexts, 2021, sec. 5.8, "Evaluating Point Forecast Accuracy." [Online]. Available: https://otexts.com/fpp3/toolbox.html. [Accessed: Dec. 6, 2026].

Local excerpt: [02_Evaluating_Forecast_Accuracy.pdf](supplemental_materials/02_Evaluating_Forecast_Accuracy.pdf). The online link opens chapter 5; the assigned section is 5.8.

## Prepared data and adapted code

[3] EAZ Inc. (A. Nguyen, Z. Saadi, and E. Boyden), "DS4002-project2: Predicting Next-Day PM2.5 Levels Based on Recent Pollution Measurements at the Albemarle Monitoring Site," GitHub repository, 2026. [Online]. Available: https://github.com/nguyena221/DS4002-project2.

The case-study CSV is copied from `data/processed/albemarle_pm25_corrected_poc_without_interpolation.csv` in the original project. The starter notebook adapts `scripts/refit_selected_model.py` and `scripts/evaluation.py`. It supplies the selected ARIMA settings without repeating the original project's model search. Attribution does not imply that EPA data is covered by a code license.

[4] U.S. Environmental Protection Agency, "AirData: Download Files." [Online]. Available: https://aqs.epa.gov/aqsweb/airdata/download_files.html. [Accessed: Dec. 6, 2026].

[5] U.S. Environmental Protection Agency, "AirData Download Files Documentation." [Online]. Available: https://aqs.epa.gov/aqsweb/airdata/FileFormats.html.

[6] U.S. Environmental Protection Agency, "U.S. EPA Quick Reference Guide to T640/T640X Data," May 13, 2024. [Online]. Available: https://www.epa.gov/system/files/documents/2024-05/quick-reference_t640-data_final_05-13-2024.pdf. [Accessed: Dec. 6, 2026].

[7] U.S. Environmental Protection Agency, "Supplemental Information on the EPA's Update of PM2.5 Data from T640/T640X PM Mass Monitors," May 13, 2024. [Online]. Available: https://www.epa.gov/system/files/documents/2024-05/2_supplemental-info_t640-data-update_final-05-13-2024.pdf. [Accessed: Dec. 6, 2026].

[8] U.S. Environmental Protection Agency, "EPA Disclaimers." [Online]. Available: https://www.epa.gov/web-policies-and-procedures/epa-disclaimers. [Accessed: Dec. 6, 2026].

## Model implementation

[9] Statsmodels Developers, "statsmodels.tsa.statespace.sarimax.SARIMAX," statsmodels 0.15.0 documentation. [Online]. Available: https://www.statsmodels.org/stable/generated/statsmodels.tsa.statespace.sarimax.SARIMAX.html. [Accessed: Dec. 6, 2026].

[10] Statsmodels Developers, "statsmodels.tsa.statespace.sarimax.SARIMAXResults.extend," statsmodels 0.15.0 documentation. [Online]. Available: https://www.statsmodels.org/stable/generated/statsmodels.tsa.statespace.sarimax.SARIMAXResults.extend.html. [Accessed: Dec. 6, 2026].

## Citation notes

Numbers above belong to this central list. The data README retains its own self-contained reference numbering. Students should number sources in the order first cited in their own briefing and include only the sources they use. Credit assistance according to the course policy.
