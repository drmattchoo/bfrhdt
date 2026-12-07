# BFR-HDT Visit 2 Moxy summary: how it works

Study: BFR-HDT, ethics HE691576, protocol V3.0
Tool: moxy-summary/index.html in this repository
Version: 1.0, 6 December 2026
Fits: BFR_HDT_Data_Template_V1.0_20261118.xlsx, sheet v2_aop, and BFR_HDT_v2_aop.csv

The page joins two files for one participant, the Visit 2 timer log and the raw Moxy export. It cuts the Moxy SmO₂ signal into five analysis windows at each tilt angle and fills the SmO₂ columns of the v2_aop sheet. Files are read in the browser only. Nothing is uploaded, so the tool stays within section 7.10 of the protocol.

## 1. Inputs

### 1.1 Timer log

The CSV downloaded from the Visit 2 timer in timer/, version 3 or later. One file can hold one participant or all participants of the day.

```
participant,date,time,epoch_ms,step_no,phase,step,event
BFR-HDT-01,2026-12-06,16:32:00,1796548320000,6,Angle 1 of 5 · +45°,+45° · AOP by Doppler,start
BFR-HDT-01,2026-12-06,16:33:15,1796548395000,6,Angle 1 of 5 · +45°,+45° · AOP by Doppler,end
```

- The page needs the columns date, time, phase, step and event. A version 2 log with no participant column is also accepted.
- Events are start, pause, resume, timer at zero, end and manual stamp. Only start and end are used to set windows.
- Times are taken from the date and time columns, the wall clock of the timer device, to the second.

### 1.2 Moxy export

The raw CSV from the Moxy monitor, sampled every 2 s.

```
 FW Part Number: …
 LUT Part Number: …

mm-dd,hh:mm:ss,SmO2 Live,SmO2 Averaged,THb,Lap,Session Ct
12-6,16:30:00,70,70,12.52,1,1
```

- The page finds the header line that starts with mm-dd and ignores the lines above it.
- The file has no year. The year and day come from the timer log.

### 1.3 Settings on the page

| Setting | Default | Use |
|---|---|---|
| Participant in timer log | first code in the file | Picks one participant when the log holds several |
| participant_id for output | the timer code | The code written into every output row. Use the template format, for example BFR-HDT-01 |
| SmO₂ column | SmO2 Live | Live or Averaged |
| Moxy clock minus phone clock, s | 0 | If the Moxy clock reads 10 s ahead of the phone, enter 10. Moxy times are shifted back by that amount |
| Treat SmO₂ = 0 as dropout | on | Zero readings are sensor dropouts and are left out of every calculation |

## 2. How the windows are set

### 2.1 Finding the steps

For each angle, the page finds these timer steps by name: stabilisation, AOP by Doppler, rest before passive inflation, cuff at 60% AOP, and deflate and recovery.

- A step's start is its start stamp.
- A step's end is its end stamp. If no end was logged, the next step's start is used.
- If a step was started more than once, the last attempt is used and a note is added.

### 2.2 The five windows at each angle

| Window code | Label | Start | End | Nominal length |
|---|---|---|---|---|
| pre | Pre-AOP 2 min | AOP start minus 120 s | AOP start | 2 min |
| aop | AOP measurement | AOP start | AOP end | as measured |
| rest | Rest before 60% | rest start | rest end | 2 min |
| cuff | 60% AOP hold | cuff start, inflation | cuff end, deflation | 3 min |
| post | Post 2 min | deflation | deflation plus 120 s | 2 min |

- The pre window is tied to the AOP start, so it is always the last 2 min before AOP, whether stabilisation ran 12 min, longer or shorter.
- A sample belongs to a window if its time is at or after the start and before the end, so no sample is counted twice.

## 3. Calculations

These follow the definitions in the template's data dictionary.

| Output | Definition |
|---|---|
| smo2_rest_pct | Mean SmO₂ in the last 60 s before AOP start |
| smo2_final_min_pct | Mean SmO₂ in the last 60 s before deflation |
| smo2_nadir_pct | Lowest 5-s rolling mean of SmO₂ between inflation and deflation. Each rolling value averages the samples in the 5 s up to and including that sample |
| time_to_nadir_s | Time from inflation to the sample where the nadir occurs |
| reox_half_time_s | Time from deflation to the first 5-s rolling mean at or above nadir + 0.5 × (rest − nadir). Searched until the end of recovery or 2 min, whichever is later. Left blank if rest is not above the nadir, or if 50% recovery is not reached |
| Window statistics | n samples, expected samples = duration ÷ median sampling interval, coverage %, mean, SD, min, max of SmO₂, mean THb |

The resting SmO₂ in v2_aop uses the template's 60-s definition. The 2-min pre-AOP mean is in the windows summary as the pre window mean.

## 4. Quality checks shown on the page

- The time range of the timer log and of the Moxy recording on that day.
- Moxy rows dated another day are left out.
- SmO₂ zero readings are counted and left out.
- Duplicate Moxy times and unreadable lines are counted and left out.
- A clear warning if the Moxy recording does not overlap the timer log.
- Per angle, added to the notes column:
  - a step not logged
  - a step started more than once
  - stabilisation under 2 min, so the pre window starts before the tilt
  - recovery under 2 min
  - any window with under 80% of the expected samples
  - 50% reoxygenation not reached

## 5. Outputs

All CSVs are UTF-8 with a byte-order mark so Excel shows ° and − correctly. Times are hh:mm:ss on the timer clock. Numbers are rounded to 1 decimal, and THb to 2.

The example rows below come from the synthetic files in examples/. They show the format only and are not study data.

### 5.1 v2_aop rows: BFR_HDT_v2_aop_<participant_id>.csv

Same 23 columns, in the same order, as BFR_HDT_v2_aop.csv. Five rows per participant, one per angle. Key: participant_id + angle_order.

| Column | Filled by this tool | Source |
|---|---|---|
| participant_id, angle_order, angle_deg | yes | keys |
| gz_g | no | formula column in the template |
| stab_start_time | yes, hh:mm | timer, stabilisation start |
| aop1_mmhg to cuff60_applied_mmhg | no | paper CRF |
| inflate_time, deflate_time | yes, hh:mm:ss | timer, 60% step start and end |
| hr_bpm, spo2_pct | no | paper CRF |
| smo2_rest_pct to reox_half_time_s | yes | Moxy, section 3 |
| stop_criteria_met | no | paper CRF |
| notes | yes, only when there is a flag | starts with "auto:" |

```
participant_id,angle_order,angle_deg,gz_g,stab_start_time,aop1_mmhg,aop2_mmhg,aop3_mmhg,aop_mean_mmhg,aop_range_mmhg,cuff60_calc_mmhg,cuff60_applied_mmhg,inflate_time,deflate_time,hr_bpm,spo2_pct,smo2_rest_pct,smo2_final_min_pct,smo2_nadir_pct,time_to_nadir_s,reox_half_time_s,stop_criteria_met,notes
BFR-HDT-01,1,45,,16:20,,,,,,,,16:35:15,16:38:15,,,72.8,42.7,41.3,173,15,,
BFR-HDT-01,2,22.5,,16:43,,,,,,,,16:58:55,17:01:55,,,70.5,47.8,46,123,11,,"auto: rest step started 2 times, last used"
BFR-HDT-01,3,9.5,,17:06,,,,,,,,17:22:10,17:25:10,,,67.2,47,44.3,150,12,,
BFR-HDT-01,4,0,,17:30,,,,,,,,17:45:25,17:48:25,,,72,42.6,41.3,167,15,,
BFR-HDT-01,5,-6,,17:53,,,,,,,,18:08:40,18:11:40,,,72,45.6,43.7,138,12,,
```

### 5.2 Windows summary: BFR_HDT_v2_nirs_windows_<participant_id>.csv

25 rows per participant: 5 angles × 5 windows. Key: participant_id + angle_order + window. This table is not yet a sheet in the template.

| Column | Type | Unit | Meaning |
|---|---|---|---|
| participant_id | text | | Participant code |
| angle_order | integer | | 1 to 5 |
| angle_deg | decimal | degrees | 45, 22.5, 9.5, 0, −6 |
| window | category | | pre, aop, rest, cuff, post |
| window_label | text | | Readable name of the window |
| start_time, end_time | time | hh:mm:ss | Window boundaries on the timer clock |
| duration_s | integer | s | Window length |
| n_samples | integer | | Valid SmO₂ samples in the window |
| expected_samples | integer | | Duration ÷ sampling interval |
| coverage_pct | integer | % | n_samples ÷ expected_samples |
| smo2_mean, smo2_sd, smo2_min, smo2_max | decimal | % | SmO₂ statistics in the window |
| thb_mean | decimal | g/dL | Mean total haemoglobin |
| smo2_column | text | | Moxy column used, Live or Averaged |

```
participant_id,angle_order,angle_deg,window,window_label,start_time,end_time,duration_s,n_samples,expected_samples,coverage_pct,smo2_mean,smo2_sd,smo2_min,smo2_max,thb_mean,smo2_column
BFR-HDT-01,1,45,pre,Pre-AOP 2 min,16:30:00,16:32:00,120,60,60,100,72.3,1.5,69,75,12.38,SmO2 Live
BFR-HDT-01,1,45,aop,AOP measurement,16:32:00,16:33:15,75,38,38,100,72.7,1.3,70,76,12.4,SmO2 Live
BFR-HDT-01,1,45,rest,Rest before 60%,16:33:15,16:35:15,120,60,60,100,70.7,1.6,68,74,12.39,SmO2 Live
BFR-HDT-01,1,45,cuff,60% AOP hold,16:35:15,16:38:15,180,90,90,100,48,7,40,68,12.41,SmO2 Live
BFR-HDT-01,1,45,post,Post 2 min,16:38:15,16:40:15,120,60,60,100,66.1,6.1,46,73,12.41,SmO2 Live
```

### 5.3 Window samples: BFR_HDT_v2_nirs_samples_<participant_id>.csv

Every Moxy sample inside the five windows, about 1,200 rows per participant. For curve fitting, area under the curve or plotting outside the page.

| Column | Meaning |
|---|---|
| participant_id, angle_order, angle_deg, window | Keys as in 5.2 |
| clock_time | Sample time on the timer clock, after any offset |
| t_in_window_s | Seconds from the window start |
| t_from_inflation_s | Seconds from 60% inflation at that angle, negative before |
| smo2_live, smo2_averaged, thb, lap, session_ct | Moxy columns as recorded, names in lower case |
| smo2_used | The SmO₂ value used in the calculations, blank if it was a dropout |

```
participant_id,angle_order,angle_deg,window,clock_time,t_in_window_s,t_from_inflation_s,smo2_live,smo2_averaged,thb,lap,session_ct,smo2_used
BFR-HDT-01,1,45,pre,16:30:00,0,-315,70,70,12.52,1,1,70
BFR-HDT-01,1,45,pre,16:30:02,2,-313,70,70,12.48,1,1,70
```

## 6. Feeding the main case record sheet

### 6.1 Into the Excel workbook by hand

1. Open the participant's five rows in the v2_aop sheet. The +45° row is angle_order 1.
2. On the page, press Copy SmO₂ block. It copies 5 rows × 5 columns, smo2_rest_pct to reox_half_time_s, tab-separated.
3. Click the smo2_rest_pct cell of the +45° row and paste.
4. Type stab_start_time, inflate_time and deflate_time from the page table if the paper CRF times are missing.

Paste only the SmO₂ block. Pasting whole rows would overwrite the AOP values and the gz_g formula.

### 6.2 Into the analysis in Python

Keep the paper CRF values in the master v2_aop file and update only the columns this tool owns, matched on participant_id + angle_order.

```python
import pandas as pd

master = pd.read_csv("BFR_HDT_v2_aop.csv", encoding="utf-8-sig")
auto = pd.read_csv("BFR_HDT_v2_aop_BFR-HDT-01.csv", encoding="utf-8-sig")

key = ["participant_id", "angle_order"]
own = ["smo2_rest_pct", "smo2_final_min_pct", "smo2_nadir_pct",
       "time_to_nadir_s", "reox_half_time_s"]

master = master.set_index(key)
master.update(auto.set_index(key)[own])
master.reset_index().to_csv("BFR_HDT_v2_aop.csv", index=False, encoding="utf-8-sig")

windows = pd.concat(pd.read_csv(f, encoding="utf-8-sig")
                    for f in ["BFR_HDT_v2_nirs_windows_BFR-HDT-01.csv"])
```

## 7. Before each session

- In the timer, enter codes in the template format, for example BFR-HDT-01, so no retyping is needed.
- Check the Moxy clock against the phone running the timer. Record the difference in seconds on the paper CRF and enter it on the page.
- Download each participant's timer CSV at the end of the visit, and the Moxy file the same day.

## 8. Open decisions

- Resting SmO₂ is defined as the last 60 s in the template. The 2-min pre-AOP mean is also available. Decide which one is the outcome before looking at the data.
- The windows summary is not a sheet in the template yet. It can be added as v2_nirs_windows with matching data dictionary rows.
- Nadir uses a 5-s rolling mean. With 2-s sampling that averages 2 to 3 samples.
