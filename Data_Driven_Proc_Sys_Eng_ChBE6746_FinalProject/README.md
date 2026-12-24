# Dynamic Microgrid Design Under Energy-Price Volatility

A linear-programming model, built with **Pyomo**, that sizes a campus microgrid
for three Georgia Tech buildings. The model chooses the capacity of solar PV,
wind, fuel cells, battery storage, a diesel generator and a natural-gas turbine
that minimises total cost over 20 years. It then tests how that optimal design
changes when energy prices rise or fall: steadily, in one season only, or in
random price shocks.

**Guiding question:** how does the price volatility of individual energy
sources affect the optimal size and mix of a microgrid?

## Highlights

- An hourly LP over a full year (8,760 hours), with about 52,600 variables and
  61,300 constraints, solved with GLPK in about 2 minutes.
- **Reproducible:** rerunning the notebook from top to bottom on the original
  data reproduces the saved base-case result exactly (Pyomo 6.11, GLPK 5.0).
- **Base case** (constant prices): 2,514 kW of solar, a 1,682 kW gas turbine
  and 720 kWh of battery storage, for an optimal 20-year cost of **$8.14 M**.
  Wind, fuel cells and diesel are never chosen.
- **Main finding:** the generation mix is robust to price shocks, but **battery
  size is not**. More frequent price events more than double the optimal
  battery capacity, so designing for price volatility can justify a larger
  battery.

<p align="center">
  <img src="figures/energy_production_base_case.png" width="85%" alt="Hourly energy supply by source in the base case">
</p>

## Why it matters

A microgrid links local generation, storage and loads so a site can run
alongside or independently of the main grid. Sizing it well avoids paying for
components that are too large or too small. Energy prices are not stable,
though: at the start of the Russia–Ukraine war, gas prices rose about 180%.
Price spikes of 20–200% during geopolitical events typically last 6–9 months.
Standard sizing studies assume a smooth yearly price trend. This project asks
what happens to the optimal design when prices move in less predictable ways.

## Model formulation

**Decision variables.** The capacity of each technology (kW, or kWh for the
battery), plus hourly variables for each source's output, battery power,
energy stored and grid exchange. Grid exchange can be negative, meaning
exports.

**Objective.** Minimise the 20-year cost: capital cost, plus 20 years of O&M
(cost per kWh × energy produced, $E_k$), plus hourly fuel and grid costs scaled
by a cost modifier $\beta_i$:

$$
\min\; \text{CapEx} + 20\sum_k \text{O\&M}_k\,E_k
+ \sum_{i=1}^{8760}\Big[\beta_i\,C_{gas,i}\Big(\tfrac{P_{fc,i}}{\eta_{fc}} + \tfrac{P_{gt,i}}{\eta_{gt}}\Big)
+ \beta_i\,C_{grid,i}\,P_{grid,i} + 20\,C_{diesel}\tfrac{P_{diesel,i}}{\eta_{diesel}}\Big]
$$

**Main constraints**
- **Load balance:** in every hour, supply from all sources plus the battery and
  the grid covers the combined building load.
- **Solar output:** irradiance (kW/m²) × 0.20 efficiency × 5 m²/kW ×
  capacity, so 1 kW per kW of capacity at 1,000 W/m².
- **Wind output:** wind speed is scaled from 10 m to a 24 m hub height with a
  log profile. Output is zero below 2.5 m/s, rises with the cube of wind speed
  between 2.5 and 10 m/s, and is at full capacity from 10 m/s.
- **Dispatchable sources:** fuel cell, diesel and gas turbine output is limited
  by each one's capacity.
- **Battery:** energy stored stays between 30% and 100% of capacity, with an
  hourly energy balance (efficiency 1.0). It starts and ends the year at 30%
  charge.
- **Area:** the total footprint must fit the available ground and roof area
  (51,561 m²). Equipment other than solar must also fit within 18,580 m² of
  ground area, because only solar may use the parking-deck area.
- **Grid exports:** limited to 1,000 kW by the existing electrical
  infrastructure.

**Cost modifier.** Each hour $i$ of each year $y$ has a price multiplier
$m_{y,i}$: 1 normally, or $\alpha$ when prices change. The multipliers compound
from year to year, and $\beta_i$ sums the resulting price levels over the 20
years:

$$\beta_i = \sum_{y=1}^{20} \prod_{k=1}^{y} m_{k,i}$$

So $\beta = 20$ when prices are constant. For a constant yearly change $\alpha$,
$\beta = \sum_{y=1}^{20} \alpha^{y}$, which is about 22.24 for a 1% yearly
increase. Setting $m_{y,i}$ differently for particular hours simulates price
events.

<details>
<summary>Parameter values</summary>

| Technology | Capital cost | O&M | Efficiency | Footprint |
|---|---|---|---|---|
| Solar PV | $1,500/kW | $0.018/kWh | 0.20 | 5 m²/kW |
| Wind | $719/kW | $0.43/kWh | – | 122.7 m²/kW |
| Fuel cell | $1,500/kW | $0.247/kWh | 0.50 | 0.36 m²/kW |
| Battery | $450/kWh | $0 | 1.0 | 0.7 m²/kWh |
| Diesel generator | $449/kW | $0.065/kWh | 0.85 | 0.013 m²/kW |
| Gas turbine | $310/kW | $0.065/kWh | 0.35 | 0.0334 m²/kW |

Diesel fuel costs $0.4339/kWh. Gas and grid prices vary hourly, from the
dataset.
</details>

## Scenarios and results

### 1. Constant yearly price change
Gas and grid prices change by the same factor $\alpha$ every year, from 0.96 to
1.04.

<p align="center">
  <img src="figures/capacity_vs_price_change.png" width="49%" alt="Optimal capacities vs yearly price change">
  <img src="figures/cost_vs_price_change.png" width="34%" alt="Optimal cost vs yearly price change">
</p>

- As prices rise, **gas-turbine capacity falls and solar rises**, because solar
  has no fuel cost.
- **Cost peaks at α ≈ 1.02 and then falls.** Exports are paid at the market
  rate, so once prices are high enough it pays to build more solar and storage
  and sell power back to the grid. Battery capacity jumps accordingly.

### 2. Seasonal price changes
The price factor applies only during one season, using fixed hour ranges of
the year for winter, spring, summer and fall. In the code this is
`season_modifier`, which is 1.01 by default.

<p align="center">
  <img src="figures/seasonal_price_change.png" width="75%" alt="Seasonal price change results">
</p>

- **Battery and gas-turbine sizes react far more than solar.**
- **Gas turbines are most sensitive to winter price events,** when demand for
  natural gas, and so its price volatility, peaks.

### 3. Random price events
Price events with α = 1.04 (`modifiers` in the code), each lasting `duration`
hours (336 by default), are placed at random across the 20 years. Events
cannot overlap.

<p align="center">
  <img src="figures/random_event_scenarios.png" width="85%" alt="Three random price-event scenarios">
</p>
<p align="center">
  <img src="figures/capacity_random_scenarios.png" width="45%" alt="Capacities for three random scenarios">
  <img src="figures/capacity_vs_number_of_events.png" width="49%" alt="Capacities vs number of events">
</p>

- **When events happen barely matters:** the optimal capacities are nearly
  identical across random event timings.
- **How many hours are affected matters a lot.** Going from 5 to 75 events
  leaves solar and the gas turbine almost unchanged, but **more than doubles
  the battery**.

## Conclusion

For a system without storage, accounting for price events would not change
the optimal design. With a battery it does: some price spikes will happen over
a 20-year life, and planning for them justifies a larger battery than a
smooth-trend analysis would suggest.

## Repository structure

```
├── microgrid_optimization.ipynb   # model, scenarios and saved results (base case)
├── figures/                       # result figures used in this README
├── environment.yml                # conda environment, including the GLPK solver
├── requirements.txt               # Python packages (install GLPK separately)
└── README.md
```

The notebook is commented step by step, and GitHub shows it with its saved
base-case outputs.

## Data

The model reads one file, `Project_data.csv`, with 8,760 hourly rows for 2022.

### Why the data files are not included

The repository holds the code and its saved results, but no CSV files:

- **`Project_data.csv`** (the model's input) includes hourly grid electricity
  prices from Georgia Tech Facilities, which may only be used by Georgia Tech
  students and employees, and building loads from Georgia Tech's metering
  system. Publishing it would make that restricted data public.
- **The raw NREL solar download** is public. It is left out because the
  notebook doesn't read it (its values are already in `Project_data.csv`) and
  because it was downloaded for the wrong location (see Known issue 1).

The `.gitignore` excludes all CSV files so that the data cannot be committed by
accident. The notebook's saved outputs show every result without the data. To
rerun the model, build a `Project_data.csv` with the columns below: the solar,
wind and natural-gas columns can be downloaded from the public sources listed,
and the building loads and electricity prices need Georgia Tech access.

| Column | Source |
|---|---|
| `Solar GHI (W/m2)` | NREL National Solar Radiation Database (NSRDB, PSM v3.2.2); see Known issue 1 |
| `Wind speed at 10m (m/s)` | NREL WIND Toolkit |
| `Krone EBB`, `Graduate Living Center` and `North Campus Parking Deck` loads (kW) | Georgia Tech Energy Watch |
| `Electricity Price ($/kWh)` | Georgia Tech Facilities |
| `Natural Gas Hourly Price ($/kWh)` | Henry Hub spot price (EIA, via FRED) |

The file also has `DATE` and `Hour` columns.

## Running the model

```bash
conda env create -f environment.yml
conda activate microgrid
jupyter notebook microgrid_optimization.ipynb   # place Project_data.csv next to it, then Run All
```

With pip, install the packages in `requirements.txt`, then install
[GLPK](https://www.gnu.org/software/glpk/) so that `glpsol` is on your PATH.

**Choosing a scenario.** These are set in the *Defining Key Microgrid
Variables* cell:
- **Constant yearly change:** set `base_multiplier` to α, with
  `total_number_of_events = 0`.
- **Random events:** set `total_number_of_events`, `duration` (hours) and
  `modifiers`.
- **Seasonal:** set `use_seasonal_modifier = True`, then choose the season and
  `season_modifier` in the seasonal cell.

The defaults give the base case.

## Known issues

These were found while preparing this repository. They are left unfixed so
that the notebook's saved results stay identical to those in the project
report.

1. **The solar data is for Washington, D.C., not Atlanta.** The NSRDB file
   used to build the dataset was downloaded for latitude 38.89, longitude
   −77.02 (central Washington, D.C.), giving about 1,544 kWh/m² of sunlight a
   year. Atlanta (about 33.78, −84.40) receives more, so the model likely
   undersizes solar. Re-downloading the 2022 NSRDB data for Georgia Tech's
   coordinates and rerunning would correct this.
2. **The parking-deck load is never added.**
   `np.add(building1, building2, building3)` treats the third array as the
   output buffer, so the total load is only Krone EBB plus Graduate Living
   Center. The fix is `building1 + building2 + building3`. In the data the
   parking deck averages only 0.03 kW, so the effect on results is negligible.
3. **The cost modifier differs from the report's formula.** The code
   compounds from $\alpha^1$ to $\alpha^{20}$, whereas the report uses
   $\alpha^0$ to $\alpha^{19}$. For example, α = 1.01 gives β = 22.24 in the
   code and 22.02 in the report. This README follows the code. It affects the
   constant-yearly-change runs (made with `base_multiplier` set to α) and the
   seasonal runs. The base case and the random-event runs start from a base of
   1.0, so they are not affected.
4. **O&M production misses one hour.** It is summed over 8,759 hours instead
   of 8,760.
5. **The report's base-case gas-turbine capacity (1,740 kW) is the α = 0.98
   value.** The model output at α = 1.00 is 1,682 kW, which is what this README
   uses.

## Team

Course project, Georgia Institute of Technology. Group 7: Jake Churchill,
Surbhi Kumar, Benjamin Wellisch, Maya Howayek and Anthony Senft.

**My contributions (Surbhi Kumar):** building the optimisation code, running
the constant-cost-modifier scenarios, compiling the data, and creating the
graphs for the report.

## References

- García Vera, Dufo-López and Bernal-Agustín (2019), *Energy Management in
  Microgrids with Renewable Energy Sources: A Literature Review*, Applied
  Sciences 9(18), 3854.
- Graça Gomes, Xu, Yang and Zhao (2021), *An optimization study on a typical
  renewable microgrid energy system with energy storage*, Energy 234.
- [NREL NSRDB](https://nsrdb.nrel.gov/) ·
  [NREL WIND Toolkit](https://www.nrel.gov/grid/wind-toolkit.html) ·
  [FRED Henry Hub spot price](https://fred.stlouisfed.org/series/DHHNGSP)
- [Pyomo](https://www.pyomo.org/) · [GLPK](https://www.gnu.org/software/glpk/)
