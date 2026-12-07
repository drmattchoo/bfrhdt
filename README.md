# BFR-HDT Visit 2 tools

Two single-file web pages for Visit 2 of the BFR head-down tilt study, which maps arterial occlusion pressure across tilt angles (Khon Kaen University, ethics HE691576, protocol V3.0).

| Tool | File | What it does |
|---|---|---|
| Visit 2 timer | timer/index.html | Step-by-step countdowns and stopwatch for the session, with time stamps logged per participant and downloaded as CSV |
| Moxy summary | moxy-summary/index.html | Joins the timer log with the raw Moxy export, cuts SmO₂ into five analysis windows at each tilt angle, and fills the SmO₂ columns of the study's v2_aop data sheet |

Both pages run in any browser, offline, with no installation. Open the HTML file directly. Files are read and kept in the browser only, and nothing is uploaded.

## Workflow

1. Run the session with the timer. Enter the participant code in the template format, for example BFR-HDT-01.
2. At the end of the visit, download the participant's timer CSV. Download the Moxy file the same day.
3. Open the Moxy summary page and load both files.
4. Download the v2_aop CSV, the windows summary and the window samples, or copy the SmO₂ block into the workbook.

## Timer

- Visit 2 sequence from protocol V3.0: pre-visit checks, NIRS fitting, 10-min upright baseline, thigh cuff, then for each angle (+45°, +22.5°, +9.5°, 0°, −6°): 12-min stabilisation, AOP by Doppler, 2-min rest, 3-min hold at 60% AOP and 5-min recovery. Then 10-min supine rest and the 1RM steps.
- Alarms at the end of each countdown, a final-minute alert at 60% AOP, and a BP reminder every 5 min during −6° head-down tilt.
- Stop criteria from the protocol are shown on the page.
- Every start, pause, resume, zero and end is time-stamped to the second under the participant code. Logs are saved in the browser on that device and can be downloaded per participant or all together as CSV.
- The page is a clock and a log only. AOP values, loads and vital signs stay on the paper CRF.

## Moxy summary

See docs/moxy-summary.md for the full method, column definitions and example output.

Windows at each angle:

| Window | Start | End |
|---|---|---|
| Pre-AOP 2 min | AOP start − 120 s | AOP start |
| AOP measurement | AOP start | AOP end |
| Rest before 60% | rest start | rest end |
| 60% AOP hold | inflation | deflation |
| Post 2 min | deflation | deflation + 120 s |

Outputs: v2_aop rows with the template's 23 columns, a windows summary with 25 rows per participant, and all Moxy samples inside the windows.

## Example files

examples/ holds a synthetic timer log and a synthetic Moxy file for trying the summary page. Both are generated and contain no study data.

## Data protection

This repository holds code and synthetic examples only. Do not commit participant data, timer logs or Moxy files from the study. Under the protocol, study files move within the team by thumb drive and are not transferred online.
