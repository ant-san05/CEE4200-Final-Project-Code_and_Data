# CEE4200-Final-Project-Code-Data
Final Project Code and Data

Group: Anthony, Violeta, Aya

## Files
- MainPlots.ipynb - all of our code is in this one notebook
- Schoharie and Ashokan In Out Flows Data.xlsx - NOAA flow data for Schoharie and Ashokan (keep in same folder as the notebook)

## Software
Utilize python 3.14.2 environment in a Jupyter notebook file.
%pip install numpy pandas matplotlib pymoo numba platypus

if platypus does not import run the following and restart kernel:
%pip uninstall -y platypus
%pip install platypus-opt

Instructions:
Access MainPlots.ipynb. All of our scrips are in one jupyter notebook. Start at the top (Storage vs Time) and go down code box by codebox to reproduce our plots. 

Notes:
1. Storage vs Time - loads the data and runs the mass balance for both reservoirs
2. SSI6 Drought Periods - finds historical droughts from inflow utilizing HW2 SSI6 methods
3. Monte Carlo Reliability - 500 synthetic 25 yr traces at 100%, 90%, 80% inflow (Schoharie cell first, Ashokan uses its functions)
4. Hedging vs No Hedging - compares storage and delivered demand with and without hedging
5. Different Demand Cut Fractions - compares cut fractions from 0 to 0.5
6. NSGA-II - optimizes the hedging trigger and cut for each reservoir (needs sections 3 and 5 run first)

Whole notebook runs in less than 3 minutes. Random seeds are set so results should match ours.