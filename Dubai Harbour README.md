# Solar-Integrated Power Pedestal: Financial Model

A Python and matplotlib financial model that projects the 8 year return on investment for a solar integrated redesign of marina power pedestals, built for a real engineering proposal at Dubai Harbour Marinas.

![8 year financial model](pedestal_financial_model.png)

## Background

Dubai Harbour Marinas operates 400 power pedestals across the marina, supplying electricity to docked boats. Dubai's intense year round solar irradiance was being absorbed directly into the pedestal bodies, trapping heat and accelerating failure of the internal electrical components. This was costing the marina AED 243,540 a year in maintenance, with 78.8% of that cost heat driven and preventable.

I designed a solar integrated pedestal in SolidWorks to fix the root cause rather than the symptom: flexible monocrystalline solar panels, a 24V LiFePO4 battery bank with MPPT charge controllers, silicone thermal padding, and active fan cooling. This repository is the financial model I built to validate whether that redesign was actually worth doing.

## What the model does

The model takes the cost data from the proposal and compares the two designs over 8 years:

- Builds an 8 year operating expense projection for the current, unmodified pedestal design.
- Builds a matching 8 year CapEx and OpEx projection for the modified pedestal, with the one time build cost (AED 1,574.10 per pedestal, AED 629,640 for 400) in Year 1.
- Calculates annual and cumulative savings, the crossover year where the modified pedestal becomes cheaper overall, and the cumulative ROI on the initial investment.
- Generates a four panel matplotlib visualization: cumulative cost over 8 years, annual OpEx comparison, annual savings, and total 8 year cost.

## Results

- Unmodified pedestal, 8 year total cost: AED 2,658,382
- Modified pedestal, 8 year total cost: AED 993,986
- Total 8 year saving: AED 1,664,396
- Cumulative ROI: 264.3%
- Crossover point: Year 3

## Assumptions and limits

- All costs escalate at 5% a year (an assumption, not a sourced rate).
- No discounting: every year's cost is counted at face value.
- Installation labour for the full 400 pedestal rollout is not included. At the pilot rate (2 engineers x 3 hours x 2 days x AED 200 per hour, so AED 2,400 per pedestal) it adds about AED 957,000, which lowers the 8 year saving to about AED 707,000 and moves the crossover to Year 6.
- No battery or solar panel replacement within the 8 years.
- No revenue from surplus solar energy, so that side of the saving is conservative.

## Tech stack

`Python` · `matplotlib` · `NumPy`

## Running it

```bash
pip install -r requirements.txt
python pedestal_roi_model.py
```

This prints the full year by year cost table to the console and saves `pedestal_financial_model.png` in the same directory.

## Files

- `pedestal_roi_model.py`: the model and the charts
- `pedestal_financial_model.png`: the chart the script produces
- [`dubai_harbour_pitch.pdf`](dubai_harbour_pitch.pdf): the presentation given to senior management

## Context

I presented this business case, together with the SolidWorks concept, to Dubai Harbour's senior management, covering all 400 pedestals marina wide. Senior management went ahead with the first phases of implementation. The yearly figures in the script come from the cost tables in that presentation; this repository rebuilds them in Python so the comparison, the crossover and the charts can be reproduced. This project is where my engineering background and my computer science interest came together most directly: CAD defined the design, and Python and matplotlib turned its costs into a case that non-engineers could evaluate and act on.
