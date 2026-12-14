# Walking More, Sitting Less: A DMAIC Process Improvement Project

I applied the Six Sigma **DMAIC** method (Define, Measure, Analyze, Improve, Control) to my own daily routine. I treated each day under my walking goal as a defect and used 50 days of data to find what was keeping my miles low and fix it.

**Result:** my average went from **3.13 to 3.63 miles a day (+16%)**, below-goal days fell from **68% to 48%**, and my sigma level rose from **about 1.0 to 1.55**.

---

## Why I did this
I sit for most of my day: at work, in class, driving DoorDash and doing remote work for Mercor. I wanted to lose weight, stay fit, and figure out what I could give up to make time to work out.

## Project at a glance

| | |
|---|---|
| **Output (Y)** | Miles walked per day (Apple Watch) |
| **Defect** | Any day under 3.45 miles (baseline + 10%) |
| **Baseline** | 10/17 – 11/10, 25 days, mean 3.13 mi, SD 1.65 |
| **After changes** | 11/14 – 12/8, 25 days, mean 3.63 mi |
| **Data type** | Continuous (miles), with a pass/fail view for sigma |
| **Sample size** | n = (1.96 × 1.65 / 0.65)² ≈ 25 days (95% confidence, ±0.65 mi) |

## DMAIC summary

**Define:** I sit most of the day, so 17 of my 25 baseline days (68%) fell below my goal. Goal: 3.45 miles a day.

**Measure:** Every night I logged data from three sources:
- **Apple Watch:** miles walked, sleep
- **Drive Safe app:** driving time, and time at places (arrival to departure)
- **Excel log:** work, class, homework, active and passive free time, weather, day type, activity, notes

**Analyze:** five tools:
1. **Process map:** after work is the one step in my day where I choose to move
2. **Fishbone:** I tested 5 causes; 3 were confirmed (working from home, no sports, 2+ hours of screens). Weather was ruled out.
3. **Pareto:** job days and screen-heavy days caused 82% of my low days
4. **Correlation:** active free time had the strongest link to miles (r = +0.68); screen time was negative (r = −0.55)
5. **Run chart:** shows the shift from before to after the change

**Discovery:** what I do after work decides my miles, not the weather or my class schedule.

**Improve:** starting 11/14, I walked on the treadmill after work or DoorDash, kept my sports nights, and swapped some TV for walking. Treadmill days averaged 4.18 miles, compared with 3.12 on other days.

**Control:** keep the nightly log, check the run chart every Sunday, set a treadmill minimum on job days, and walk before Wed/Thu class.

## Sigma quality level

| | Defect rate | DPMO | Sigma (1.5 shift) |
|---|---|---|---|
| Before | 68% | 680,000 | ~1.0 |
| After | 48% | 480,000 | ~1.55 |

Sigma = `NORM.S.INV(1 − DPMO/1,000,000) + 1.5`

## Repository contents

| File | What it is |
|---|---|
| `Process_Improvement_Project.pptx` | Full presentation: 1-slide storyboard + backup slides |
| `Miles_Per_Day_Data_Collection.xlsx` | Raw daily log, analysis sheets and charts |

## Next steps
- Get below-goal days under 30% (about 2 sigma)
- Collect more data on the link between sleep and miles

## Tools used
Microsoft Excel · PowerPoint · Apple Watch · Drive Safe app

---
*Built for a Data Analysis and Decision Making course, December 2026.*
