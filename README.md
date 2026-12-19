# Care Transition Efficiency & Placement Outcome Analytics

Analysis of how efficiently unaccompanied children move through the care pipeline:
**CBP custody → HHS care → sponsor placement.**

Most reporting tracks how many children are in custody. This project looks at the *process*:
how quickly children are transferred, whether discharges keep pace, and when delays build up.

## Dataset
Daily reporting data, 12 Jan 2023 to 21 Dec 2025 (720 reports), with these columns:

| Column | Meaning |
|---|---|
| Date | Reporting date |
| Children apprehended and placed in CBP custody | Daily intake |
| Children in CBP custody | Active CBP care load |
| Children transferred out of CBP custody | Flow into HHS |
| Children in HHS Care | Active HHS care load |
| Children discharged from HHS Care | Placements with sponsors |

## Methodology
1. **Cleaning:** fixed data types, removed duplicates, sorted by date (no missing values or duplicate dates found).
2. **KPIs** (formulas are my own working definitions):

| KPI | Definition |
|---|---|
| Transfer Efficiency | Transfers ÷ children in CBP custody |
| Discharge Effectiveness | Discharges ÷ children in HHS care |
| Pipeline Throughput (30-day) | Discharges ÷ transfers into HHS, summed over 30 days |
| Backlog Accumulation Rate (30-day) | Average daily change in HHS care load. Above 0 = growing |
| Outcome Stability (30-day) | 1 ÷ (1 + coefficient of variation of discharges). Closer to 1 = more consistent |

3. **Pattern analysis:** month-over-month trends and Sunday vs Monday-Thursday comparison.
4. **Bottleneck detection:** a stagnation period is 7 or more consecutive reports in the bottom 25% of discharge effectiveness.

## Key findings
- **HHS care load fell about 78%**, from a peak of roughly 11,500 in December 2023 to about 2,500 in December 2025.
- **Discharge effectiveness was weak for much of 2025.** All 4 stagnation periods fall between March and December 2025. The longest (69 reports, 11 Sep to 21 Dec 2025) was still ongoing when the data ends.
- **CBP to HHS transfers are not the main long-term bottleneck.** Median transfer efficiency is 0.70, and CBP custody stays small compared with HHS care.
- **Sunday median discharge effectiveness is 3.5%, vs 2.5% Mon-Thu.** This may include activity from unreported days.

## Limitations
- Data is reported almost only Sunday to Thursday (no Saturday reports, 2 Friday reports), so a full weekday vs weekend comparison is not possible.
- The data is aggregated with no individual IDs, so actual time to reunification cannot be measured. The metrics are proxies for delay.
- Children can enter or leave care in ways not captured here, so the backlog and throughput figures are approximate.
- These findings show patterns, not causes. Policy or reporting changes could explain them.

## Repository contents
- `UAC_Care_Transition_Analysis.ipynb`: full analysis notebook
- `results/`: charts and tables produced by the notebook
- `requirements.txt`: Python libraries used

## How to run
Open the notebook in Google Colab, choose **Runtime → Run all**, and upload the dataset when prompted.

## Tools
Python, pandas, NumPy, Matplotlib, Google Colab
