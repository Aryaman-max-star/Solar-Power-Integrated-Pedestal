<div align="center">

# Solar-Integrated Power Pedestal

### 8 years of data. One clear winner.

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![matplotlib](https://img.shields.io/badge/matplotlib-financial%20charts-11557C)
![NumPy](https://img.shields.io/badge/NumPy-model%20maths-013243?logo=numpy&logoColor=white)
![Status](https://img.shields.io/badge/status-pilot%20under%20test%20in%20Dubai-1f8a5b)

A Python and matplotlib financial model for a solar-integrated redesign of marina power pedestals, built for a real engineering proposal at **Dubai Harbour Marinas**.

</div>

---

## Headline numbers

| | Figure | Basis |
|:--|--:|:--|
| **Headline saving** | **AED 2.6 million** | Gross, before modification costs (the 8-year cost of the current pedestal) |
| **Net saving (estimate)** | **AED 1.7 to 2.6 million** | After estimated expenses. Network and installation costs are an early estimate |
| Model net saving | AED 1,664,396 | 8 years, with the AED 629,640 build cost in Year 1 |
| Cumulative ROI | 264.3% | Model output |
| Crossover | Year 3 | Year 6 once rollout labour is included |

![8 year financial model](pedestal_financial_model.png)

---

## The problem

Dubai Harbour Marinas runs **400 power pedestals** supplying electricity to docked boats. Intense year-round solar irradiance was being absorbed into the pedestal bodies, trapping heat and accelerating failure of the internal electrical components.

- Annual maintenance cost: **AED 243,540**
- Share that is heat driven and preventable: **78.8%**

## The design

I designed a solar-integrated pedestal in SolidWorks to fix the root cause rather than the symptom:

| Component | Purpose |
|:--|:--|
| Flexible monocrystalline solar panels | Local power generation |
| 24 V LiFePO4 battery bank with MPPT controllers | Energy storage and charge control |
| Silicone thermal padding | Heat transfer away from electronics |
| Active fan cooling | Keeps internal temperature down |

This repository is the financial model I built to check whether that redesign was actually worth doing.

## What the model does

The model takes the cost data from the proposal and compares the two designs over 8 years:

- Projects 8 years of operating expense for the **current, unmodified** pedestal.
- Projects 8 years of CapEx and OpEx for the **modified** pedestal, with a one-time build cost of AED 1,574.10 per pedestal (AED 629,640 for 400) in Year 1.
- Calculates annual and cumulative savings, the crossover year, and cumulative ROI.
- Generates a four-panel matplotlib chart: cumulative cost, annual OpEx, annual savings, and 8-year total cost.

## Results in detail

| Measure | Value |
|:--|--:|
| Unmodified pedestal, 8-year total cost | AED 2,658,382 |
| Modified pedestal, 8-year total cost (incl. Year 1 build) | AED 993,986 |
| Total 8-year saving in the model | AED 1,664,396 |
| Cumulative ROI | 264.3% |
| Crossover point | Year 3 |

## Assumptions and limits

> These matter. The saving is a projection, not a realised figure.

- **Escalation:** all costs rise 5% a year. This is an assumption, not a sourced rate.
- **No discounting:** every year's cost is counted at face value.
- **Rollout labour excluded from the model:** at the pilot rate (2 engineers x 3 hours x 2 days x AED 200 per hour, AED 2,400 per pedestal) it adds about AED 957,000. That lowers the 8-year saving to about AED 707,000 and moves the crossover to Year 6.
- **No replacements:** no battery or solar panel replacement within the 8 years.
- **No energy revenue:** surplus solar energy is not sold, so that side of the saving is conservative.

## Project status

| Stage | Status |
|:--|:--|
| Design (SolidWorks concept) | Complete |
| Financial case presented to senior management | Complete |
| Senior management approval | Approved for implementation, starting with **Phase 1A** |
| Phase 1A: single pilot pedestal | **Now under test in Dubai** |
| Full 400-pedestal rollout | Not started. Depends on pilot data |

## Running it

```bash
pip install -r requirements.txt
python pedestal_roi_model.py
```

Prints the year-by-year cost table to the console and saves `pedestal_financial_model.png` in the same directory.

## Files

| File | Contents |
|:--|:--|
| `pedestal_roi_model.py` | The model and the charts |
| `pedestal_financial_model.png` | The chart the script produces |
| [`dubai_harbour_pitch.pdf`](dubai_harbour_pitch.pdf) | The presentation given to senior management |

## Tech stack

`Python` · `matplotlib` · `NumPy`

---

<div align="center">

**CAD defined the design. Python turned its costs into a case that non-engineers could evaluate and act on.**

</div>
