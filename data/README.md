# Case-study dataset

## File and scope

Use [albemarle_pm25_corrected_poc_without_interpolation.csv](albemarle_pm25_corrected_poc_without_interpolation.csv). This prepared dataset was adapted from [EAZ Inc.'s DS4002 Project 2](https://github.com/nguyena221/DS4002-project2), using EPA AirData daily PM2.5 summaries [1], [2]. Students do not need to download nationwide archives or repeat instrument selection.

One row represents one local calendar day at Albemarle High School, AQS site **51-003-0001**, from January 1, 2021 through December 31, 2025. The file has **1,826 rows, 1,759 observed concentrations, and 67 missing concentrations**. PM2.5 units are micrograms per cubic meter at local conditions (ug/m3). Missing measurements are blank, not zero. No interpolation or forward filling has been applied.

| Year | Calendar days | Observed | Missing |
| --- | ---: | ---: | ---: |
| 2021 | 365 | 348 | 17 |
| 2022 | 365 | 337 | 28 |
| 2023 | 365 | 359 | 6 |
| 2024 | 366 | 353 | 13 |
| 2025 | 365 | 362 | 3 |

## Preparation and provenance

The original project downloaded EPA daily parameter 88101 files for 2021-2025 [1]. It selected this site's `1 HOUR` summaries, whose Arithmetic Mean already represents the daily mean of underlying hourly readings [2]. Days with fewer than 18 hourly observations were left missing. Repeated eligible summaries were resolved by preferring event-included summaries, then summaries labeled None, then event-excluded summaries. The complete daily calendar was retained.

The corrected series uses **POC 23/method 736 before August 1, 2023**, and **POC 3/method 636 from that date onward**, at the same site. These represent retrospectively corrected history and collection-time alignment, respectively [3], [4]. The project did not calculate its own instrument correction. Historical revisions mean this dataset does not recreate exactly what measurements were available in real time.

## Data dictionary

CSV files do not enforce data types; the types below describe how to interpret each column.

| Column | Type | Meaning |
| --- | --- | --- |
| Date | Date | Local calendar date (YYYY-MM-DD); unique and complete daily calendar. |
| PM2.5 | Numeric | Observed daily average concentration in ug/m3; 67 blanks. This is the forecasting target. |
| Observation_Count | Numeric count | Number of underlying hourly readings; blank on missing days. |
| Observation_Percent | Numeric | Percentage of expected readings obtained; measures completeness, not uncertainty. Blank on missing days. |
| Event_Type | Category | Event-summary label. Original preprocessing exported the source category None as blank; a blank here alone does not mean PM2.5 is missing. |
| Method_Code | Identifier | 736 before the method transition, 636 afterward; blank on missing days. Codes may appear as 736.0 or 636.0 in the CSV. |
| Method_Name | Text | Description of the selected measurement method; blank on missing days. |

The supplied forecasting activity uses Date and PM2.5. Other fields explain measurement provenance and coverage; they are not required forecasting inputs.

## Use in this case study

Fit the supplied ARIMA(2,1,3) model on 2021-2024 and evaluate rolling next-day forecasts on 2025. Keep missing values unfilled and preserve all calendar dates. Score ARIMA and persistence on the same dates with observed concentrations on both the target day and previous calendar day. Missing or estimated values must not become scoring targets.

## Source terms and responsible use

EPA provides public downloads, but publication alone does not establish that every contributed record is a federal government work. No dataset-specific license was identified on the download page. Credit EPA, the reporting agencies, and the original project; consult EPA's disclaimer for source terms [5]. A code license does not automatically relicense source data.

This is an academic exercise, not official public-health guidance. One site does not represent all personal exposures. Missing periods, historical revisions, method changes, and sudden pollution changes limit interpretation.

## References


[1] U.S. Environmental Protection Agency, "AirData Download Files." [Online]. Available: https://aqs.epa.gov/aqsweb/airdata/download_files.html. [Accessed: Oct. 23, 2026].

[2] U.S. Environmental Protection Agency, "AirData Download Files Documentation," Dec. 1, 2015. [Online]. Available: https://aqs.epa.gov/aqsweb/airdata/FileFormats.html. [Accessed: Oct. 23, 2026].

[3] U.S. Environmental Protection Agency, "U.S. EPA Quick Reference Guide to T640/T640X Data," May 13, 2024. [Online]. Available: https://www.epa.gov/system/files/documents/2024-05/quick-reference_t640-data_final_05-13-2024.pdf. [Accessed: Oct. 23, 2026].

[4] U.S. Environmental Protection Agency, "Supplemental Information on the EPA's Update of PM2.5 Data from T640/T640X PM Mass Monitors," May 13, 2024. [Online]. Available: https://www.epa.gov/system/files/documents/2024-05/2_supplemental-info_t640-data-update_final-05-13-2024.pdf. [Accessed: Oct. 23, 2026].

[5] U.S. Environmental Protection Agency, "EPA Disclaimers." [Online]. Available: https://www.epa.gov/web-policies-and-procedures/epa-disclaimers. [Accessed: Oct. 23, 2026].
