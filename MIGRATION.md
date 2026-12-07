# Migration notes: from linopy / gurobipy / PyPSA to GAMSPy

This repository is a port of [martavp/integrated-energy-grids](https://github.com/martavp/integrated-energy-grids)
in which every optimization model is written in [GAMSPy](https://gamspy.readthedocs.io).
Notebooks that only use `numpy`, `pandas`, `matplotlib` or `networkx` are unchanged apart from
installation notes. This file records how the models were translated, so that new problems can be
written in the same style.

## What changed

| Original | GAMSPy version |
| --- | --- |
| `environment.yaml` / `requirements.txt` (conda / pip) | `pyproject.toml` + `uv.lock` (uv) |
| `intro-gurobi.md` (Gurobi license) | `intro-gamspy-license.md` (GAMSPy license) |
| `intro-linopy.ipynb` | `intro-gamspy.ipynb` |
| `intro-gurobipy.ipynb` (quadratic constraints, `abs`) | `intro-gamspy-nonlinear.ipynb` |
| `intro-pypsa.ipynb` | `intro-energy-models.ipynb` (building PyPSA-style models by hand in GAMSPy; `n.plot()` is replaced by a small `plot_network` function, and the optional SciGRID example is a GAMSPy DC power flow model, see below) |
| Problems using `linopy`, `gurobipy`, `pypsa` | same file names, explicit GAMSPy models |
| `Problems/testing.ipynb`, `Problems/tutorial_connectiong_several_countries.ipynb` | removed (scratch notebooks, not part of the book) |

PyPSA is a modelling *framework*: `n.add(...)` + `n.optimize()` builds the linear program for you.
In this port the linear program is written out explicitly with GAMSPy sets, parameters, variables and
equations. The notebooks therefore show the full mathematical model next to the code.

## Conventions

**Imports and container.** Import the symbols you need from `gamspy` and create one `Container` per model:

```python
from gamspy import Container, Set, Parameter, Variable, Equation, Model, Sum, Sense
m = Container()
```

**Names.** The Python variable name and the GAMS symbol name are the same (`cap = Variable(m, "cap", ...)`).
GAMS names are **case-insensitive**: `G` and `g` cannot coexist. Avoid GAMS reserved words as names
(`sum`, `prod`, `ord`, `card`, `eq`, `ne`, `lt`, `le`, `gt`, `ge`, `and`, `or`, `not`, `xor`, `yes`, `no`,
`inf`, `eps`, `na`, `undf`, `set`, `model`, `all`, `if`, `loop`, `while`, `for`, `option`, `solve`, ...).
Common choices: `cap` (capacity $G_s$), `gen` (dispatch $g_{s,t}$), `flow`, `theta`, `soc`, `balance`.

**Scalars from numpy/pandas.** Wrap numpy scalars in `float()` before combining them with GAMSPy
expressions (`eta = float(costs.at["battery inverter", "efficiency"])`). A `numpy.float64` on the left
of `*` makes numpy try to iterate over the GAMSPy expression and fails.

**Time.** Set elements are strings. Hourly snapshots are labelled `"%Y-%m-%d %H:%M"`; keep the matching
`pandas.DatetimeIndex` to map results back. Use `t.lag(1, "circular")` for cyclic storage and
`t.lag(1)` (with an explicit initial condition on `t.first`) for non-cyclic storage.

**Data in.** Parameters take long-format records: one column per domain set and a value column, e.g.
`Parameter(m, "cf", domain=[t, s], records=df.stack().reset_index())`. Scalars: `Parameter(m, "x", records=3.0)`
or plain Python floats.

**Results out.**
- scalar variable: `x.toValue()`; objective: `model.objective_value`
- indexed variable: `x.records` (columns `level`, `marginal`, ...), `x.toDense()` (numpy, set order),
  `x.pivot(index="t", columns="s")` for 2-D. `pivot` drops zeros: `reindex(..., fill_value=0)` afterwards.
- duals: `eq.toDense("marginal")` (dense, set order, zeros included) or `eq.records.marginal`;
  for a scalar equation `eq.records.marginal.item()`.
- GAMS reports zero marginals as EPS, which arrive as `-0.0`; add `+ 0.0` where it matters for display.
- `m.getEquations()` also returns the objective equation GAMSPy generates once a `Model` exists:
  list equations explicitly when you build a second model or a table of duals.
- Grouping records: use `df.groupby("s")["level"]`, not `df.groupby("s").level` (that is a
  `GroupBy` attribute, not the column).

**Dual sign convention.** A GAMS marginal is $\partial(\text{objective})/\partial(\text{right-hand side})$.
For a minimisation with a balance written as `supply == demand`, the marginal is the (positive) price.
For a `<=` capacity constraint in a minimisation the marginal is $\le 0$. When the original notebook
reports a multiplier with the opposite sign (e.g. PyPSA's `mu_upper`), negate it and say so.

**Model and solve.**

```python
model = Model(m, "dispatch", equations=m.getEquations(), problem="LP", sense=Sense.MIN, objective=total_cost)
model.solve()
```

Default solvers: CPLEX (LP/MIP), CONOPT (NLP/QCP), PATH (CNS/MCP). Do not hard-code a solver unless the
problem needs it. The objective must be an expression (or a *free* variable).

Scenarios: change parameter records (`param.setRecords(...)`) or bounds (`x.fx[...]`, `x.up[...]`) and
call `model.solve()` again. To release a fixed variable set `x.lo[...] = 0` and `x.up[...] = float("inf")`.
To switch an asset between fixed and extendable, sum its capital cost over a dynamic subset (created
empty) and `setRecords` it. To switch constraints on and off, build several `Model`s from the same
container with different `equations=` lists.

Non-cyclic storage with an initial level needs only one equation, because `t.lag(1)` is empty in the
first hour: `e[t] == e[t.lag(1)] + e_initial.where[t.first] - p[t]`.

An infeasible model does not raise an exception: check `model.status` (e.g. `ModelStatus.InfeasibleNoSolution`).

Badly scaled nonlinear models (e.g. the gas network of Problem 6.3, with flows of 1e8 kg/s and squared
pressures of 1e24 Pa²) need scaling: set `var.scale` / `eq.scale` and solve with
`options=Options(enable_scaling=True)`.

Keep GAMSPy symbols and plain Python variables apart: loop variables such as `for t in ...` silently
overwrite a set called `t`.

AC power flow (`n.pf()`) is a square system of equations: solve it as `problem="CNS"` (PATH). Fixed
variables (slack voltage, PQ injections) are allowed. CONOPT on the same system reported "solved" with
inaccurate levels for the tiny per-unit angles of these networks.

## PyPSA components as equations

| PyPSA | GAMSPy formulation |
| --- | --- |
| `Bus` | element of a set `n`; one balance equation per bus and snapshot; its marginal is the locational price |
| `Load` (`p_set`) | parameter on the right-hand side of the bus balance |
| `Generator` | `0 <= gen[s,t] <= p_max_pu[s,t] * cap[s]` (`p_min_pu` gives a lower bound); `cap` is fixed (`.fx`) unless extendable |
| `Line` (linear power flow) | `flow[l,t] = (theta[i,t] - theta[j,t]) / x[l]`, one slack-bus angle fixed to 0; $\lvert$flow$\rvert \le$ `s_nom`. Equivalent to PyPSA's cycle-based KVL |
| `Link` | withdraws `p[k,t]` at `bus0`, injects `efficiency * p[k,t]` at `bus1` (and `efficiency2 * p` at `bus2`); `p_min_pu * p_nom <= p <= p_max_pu * p_nom` |
| `Store` | `e[t] = (1 - standing_loss) * e[t-1] - p[t]`; `0 <= e <= e_nom`; cyclic via `t.lag(1, "circular")`, otherwise `e_initial` at the first snapshot |
| `StorageUnit` | charge/discharge variables, `soc <= max_hours * p_nom`, `soc[t] = soc[t-1] + eta_store * store - dispatch / eta_dispatch` |
| `GlobalConstraint` (CO2) | `Sum((s,t), gen[s,t] / efficiency[s] * co2_emissions[s]) <= limit`; its marginal is the CO2 price |
| objective | `Sum(capital_cost * cap)` over **extendable** assets + `Sum(marginal_cost * gen)`. Like PyPSA, the capital cost of fixed (non-extendable) assets is a constant and is left out |
| `n.pf()` / `n.lpf()` | power flow equations as a GAMSPy model (CNS/NLP) or plain linear algebra |
| `n.plot()` | `matplotlib` (and `cartopy` for maps) |
| `n.statistics` | explicit `pandas` calculations from the results |

## Technology data

Cost assumptions are read from [PyPSA/technology-data](https://github.com/PyPSA/technology-data).
The original notebooks read the `master` branch, whose numbers have changed since the solutions were
written. The port pins release **v0.11.0**, which reproduces the numbers quoted in the problem statements:

```python
url = f"https://raw.githubusercontent.com/PyPSA/technology-data/v0.11.0/outputs/costs_{year}.csv"
```

Exception: the original solution of Problem 12.2 was computed with release v0.12.0 (different direct air
capture assumptions), so that notebook pins v0.12.0. The original also passed the DAC CO2 efficiency as
`efficiency32` instead of `efficiency2`, so PyPSA silently used its default of 1 tCO2/MWh_el instead of
`1 / electricity_input` (1.82 tCO2/MWh_el). The port fixes this bug and uses the intended value, so its
results differ from the published solution (system cost 0.045 instead of 0.052 bn EUR/a, methanol cost
224 instead of 259 EUR/MWh). The numbers quoted in the text were updated, and a note in the notebook
describes the bug.

## pandas 3

The environment uses pandas 3. Two behaviours changed with respect to the original notebooks:
`DataFrame.plot.bar` on a `DatetimeIndex` places bars at real dates (use `df.set_axis(df.index.hour)`
for hourly bar charts) and `pd.concat(..., axis=1)` of series with different indexes needs `sort=True`.

## Verification

Each ported notebook was executed and its results compared with the outputs stored in the original
notebook (objective values, capacities, dispatch totals, prices / multipliers). Where results differ
(alternative optima, degenerate duals, local optima of non-convex problems) the notebook says so.
The main cases are:

- Problem 5.4c: link flows of the NTC model are not unique (links have no cost); same dispatch and cost.
- Problems 10.1 / 10.2: the split of generation between countries and the line utilisation are not
  unique when the line is not congested; objectives, prices, CO2 prices and emissions are identical.
- Problem 11.2: the hourly split of battery / EV charging on the plotted day is an alternative optimum.
- Problem 6.1f and 7.3b: flows / the split between equally cheap heat-pump and boiler heat are not unique.
- Problem 6.3: both supply routes cost 15 EUR/kg and there are no pressure bounds, so every split of the
  supply is a global optimum (objective 3e9 EUR). The notebook shows two optimal solutions from different
  starting points and fixes two typos of the formulation (demand node, last Weymouth equation).
- `intro-energy-models`, SciGRID example: the network is read from PyPSA's example file (release v1.4.0)
  with `netCDF4`. Line reactances come from PyPSA's standard line types (`x_per_length * length /
  num_parallel`, per unit `x / v_nom^2`; transformers `x / s_nom`), and KVL is written with voltage angles
  instead of PyPSA's cycle basis. Objective (9,199,288 EUR) and the mean LMP of every bus are identical to
  `n.optimize()` in PyPSA.
- Problem 9.3: the original summed `n.statistics.capex() + opex()`, which is NaN for storage units, so
  the battery cost was missing from the cost plot. The port includes it.

Notebooks that do not use optimization were re-executed with the new environment. `Problem01.05` needs an
ERA5 file (`Data/europe-2013-era5.nc`) that is not in the repository, so its stored outputs are kept.

The solution of the unit-conversion exercise (Tasks 11 and 12) in `intro-python` called a `to_joule`
function that is not defined in the original notebook (its published outputs came from a session in which
it existed). The port adds `to_joule` and fixes the factors for toe and tce, which had the wrong sign of
the exponent (`x /= 2.388e11` instead of `x *= 2.388e-11`), so `convert_unit(200, "toe")` gives
2.33e9 Wh (consistent with 11.63 GWh/ktoe from Task 10) instead of the published 1.33e10 Wh.
