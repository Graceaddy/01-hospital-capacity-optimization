# Hospital Capacity Planning and Patient Admission Optimization Under Resource Constraints and Uncertainty

## Project overview

This project develops mathematical optimization models for hospital patient admission and capacity planning. It studies how limited beds and nursing resources can be allocated across patient groups, how capacity expansion affects operational outcomes, and how investment decisions can be made when demand is uncertain.

**Scope note:** All datasets, demand scenarios, costs, penalty weights, and resource assumptions are synthetic and illustrative. The results are not based on a real hospital and are not clinical advice or operational recommendations for an actual healthcare provider.

## Research questions

1. How should a hospital allocate limited beds to patient groups over time while accounting for length of stay, waiting limits, nursing requirements, and bed compatibility?
2. How do additional beds and nursing capacity affect admissions, transfers, waiting, and operational penalties?
3. How should capacity expansion decisions be made when future demand is uncertain?
4. How robust are the resulting solutions under low-, normal-, and high-demand scenarios?
5. Do independent feasibility and objective checks confirm the reported optimization results?

## Project workflow

| Notebook | Purpose |
|---|---|
| `01_hospital_data_setup.ipynb` | Creates the synthetic hospital input datasets |
| `02_deterministic_hospital_optimization.ipynb` | Builds and solves the deterministic admission model |
| `03_integrated_capacity_expansion.ipynb` | Optimizes capacity expansion alongside operations |
| `04_stochastic_hospital_optimization.ipynb` | Models uncertain demand and compares expansion budgets |
| `05_stochastic_model_validation.ipynb` | Independently validates stochastic solutions |
| `06_results_comparison_and_insights.ipynb` | Consolidates results, visualizations, and insights |

## Data and planning assumptions

The synthetic hospital has three bed types:

| Bed type | Initial capacity |
|---|---:|
| ICU | 12 |
| Medical | 45 |
| Surgical | 25 |
| **Total** | **82** |

Three patient groups are represented:

| Patient group | Length of stay | Maximum waiting time | Nursing hours per occupied patient-day |
|---|---:|---:|---:|
| Critical | 3 days | 0 days | 8 |
| Acute Medical | 4 days | 1 day | 4 |
| Elective Surgical | 3 days | 3 days | 5 |

The initial daily nursing capacity is 360 hours and the daily transfer capacity is 5 patients. The planning horizon contains 7 arrival days, 10 admission days, and 13 occupancy days.

## Mathematical formulation

The following notation summarizes the model structure implemented in the notebooks.

### Sets and indices

- \(g \in G\): patient groups
- \(b \in B\): bed types
- \(t \in T\): patient arrival days
- \(a \in A\): possible admission days
- \(d \in D\): occupancy days
- \(s \in S\): demand scenarios

### Main parameters

- \(D_{gt}\): demand for group \(g\) arriving on day \(t\)
- \(C_b\): initial capacity of bed type \(b\)
- \(H_d\): available nursing hours on day \(d\)
- \(R_t\): transfer capacity associated with arrival day \(t\)
- \(L_g\): length of stay for group \(g\)
- \(h_g\): nursing hours required per occupied patient-day for group \(g\)
- \(W_g\): maximum permitted waiting time for group \(g\)
- \(q_{gb}\): bed compatibility indicator (1 if compatible, 0 otherwise)
- \(c_g^w,c_g^r,c_g^u\): waiting, transfer, and unmet-demand penalty coefficients
- \(c_{gb}^b\): bed-preference penalty per occupied patient-day

### 1. Deterministic patient admission model

**Decision variables**

- \(x_{gtab}\): patients from group \(g\), arriving on day \(t\), admitted on day \(a\), assigned to bed type \(b\)
- \(r_{gt}\): transferred patients
- \(u_{gt}\): unmet demand

The model minimizes waiting, transfer, unmet-demand, and bed-preference penalties:

\[
\min Z =
\sum_{g,t,a,b} c_g^w(a-t)x_{gtab}
+\sum_{g,t}c_g^r r_{gt}
+\sum_{g,t}c_g^u u_{gt}
+\sum_{g,t,a,b}c_{gb}^b L_g x_{gtab}.
\]

The main constraints are:

**Demand balance**

\[
\sum_{a,b}x_{gtab}+r_{gt}+u_{gt}=D_{gt}
\qquad \forall g,t.
\]

**Bed capacity**

\[
\sum_{\substack{g,t,a:\\a\le d<a+L_g}}x_{gtab}
\le C_b
\qquad \forall b,d.
\]

**Nursing capacity**

\[
\sum_{\substack{g,t,a,b:\\a\le d<a+L_g}}
h_gx_{gtab}
\le H_d
\qquad \forall d.
\]

**Transfer capacity**

\[
\sum_g r_{gt}\le R_t
\qquad \forall t.
\]

Admissions must occur within each group's permitted waiting window. Assignments to incompatible bed types are prohibited. The allocation, transfer, and unmet-demand variables are nonnegative integers:

\[
x_{gtab},r_{gt},u_{gt}\in\mathbb{Z}_{\ge 0}.
\]

### 2. Integrated capacity expansion model

The integrated model adds expansion decisions:

- \(e_b\): additional beds of type \(b\), nonnegative integers
- \(e_N\): additional nursing hours per day, nonnegative continuous

The capacity constraints become:

\[
\sum_{\substack{g,t,a:\\a\le d<a+L_g}}x_{gtab}
\le C_b+e_b
\qquad \forall b,d,
\]

\[
\sum_{\substack{g,t,a,b:\\a\le d<a+L_g}}
h_gx_{gtab}
\le H_d+e_N
\qquad \forall d.
\]

Expansion expenditure over the 13-day planning horizon is:

\[
E=13\left(300e_{\mathrm{ICU}}
+150e_{\mathrm{Medical}}
+120e_{\mathrm{Surgical}}
+40e_N\right),
\]

subject to:

\[
E\le B,
\]

where \(B\) is the available expansion budget.

The notebook uses a two-stage procedure:

1. Stage 1 minimizes the operational penalty under the investment budget.
2. Stage 2 minimizes expansion expenditure while preserving the Stage 1 operational objective within the numerical tolerance used in the implementation.

### 3. Stochastic demand and two-stage optimization

The stochastic model uses three demand scenarios:

| Scenario | Demand multiplier | Probability |
|---|---:|---:|
| Low | 0.80 | 0.25 |
| Normal | 1.00 | 0.50 |
| High | 1.20 | 0.25 |

Scenario demand is generated as:

\[
D_{gts}=\operatorname{round}(D_{gt}\lambda_s),
\]

where \(\lambda_s\) is the demand multiplier for scenario \(s\). Scenario probabilities sum to one.

**First-stage decisions**, made before the scenario is known, are the additional ICU, Medical, and Surgical beds and additional nursing hours per day. These decisions are shared across scenarios.

**Second-stage decisions**, made after a scenario is realized, are scenario-dependent patient allocations \(x_{gtabs}\), transfers \(r_{gts}\), and unmet demand \(u_{gts}\).

For each scenario \(s\), the operational penalty is:

\[
\begin{aligned}
Z_s={}&
\sum_{g,t,a,b}c_g^w(a-t)x_{gtabs}
+\sum_{g,t}c_g^r r_{gts}\\
&+\sum_{g,t}c_g^u u_{gts}
+\sum_{g,t,a,b}c_{gb}^bL_gx_{gtabs}.
\end{aligned}
\]

The expected operational penalty is:

\[
\min Z_{\mathrm{expected}}
=\sum_{s\in S}p_sZ_s,
\]

where \(p_s\) is the probability of scenario \(s\).

Demand balance, bed capacity, nursing capacity, transfer capacity, admission windows, compatibility, and variable-domain restrictions apply to each scenario. Expansion decisions remain common across scenarios. As in the integrated model, the stochastic model first minimizes expected operational penalty and then minimizes expansion expenditure while preserving the best expected operational objective within the implementation tolerance.

### 4. High-demand resilience experiment

The high-demand resilience experiment is a separate stress test. It examines the expansion required to serve the constructed high-demand case locally and then refines the admission schedule to reduce waiting. Its results are not directly comparable to the probability-weighted stochastic objective because the demand condition and optimization purpose differ.

## Selected results

### Deterministic and integrated capacity planning

- The deterministic baseline serves 175 of 179 patients locally, transfers 4, and leaves no demand unmet.
- The deterministic capacity-expansion experiment adds 5 Medical beds at an illustrative expenditure of €9,750. It serves all 179 patients locally, with no transfers or unmet demand.
- In that deterministic expansion experiment, waiting days increase from 72 to 93. Improving local admission and transfer outcomes does not necessarily improve every performance measure.

### Stochastic budget sensitivity

| Budget | Expected operational penalty | Expansion expenditure |
|---:|---:|---:|
| €10,000 | 28,881.25 | €9,750 |
| €12,000 | 27,118.75 | €11,700 |
| €15,000 | 25,812.50 | €14,690 |
| €20,000 | 23,356.25 | €19,760 |
| €25,000 | 21,262.50 | €24,570 |

At the €20,000 budget, the selected expansion is 8 additional Medical beds and 8 additional nursing hours per day, at an expenditure of €19,760.

Expected stochastic results at this budget are 174.25 local admissions, 4.75 transfers, zero unmet demand, and 82.75 waiting days. These are probability-weighted expected values and can be fractional.

### High-demand resilience

The separate high-demand resilience experiment requires 3 additional ICU beds, 12 additional Medical beds, and 48 additional nursing hours per day. The illustrative expansion expenditure is €60,060. Under this constructed stress test, all 217 patients are admitted locally. The refined admission schedule has 156 total waiting days.

## Independent validation

The stochastic solutions are checked in a separate validation notebook. Checks cover demand balance, bed capacity, nursing capacity, transfer capacity, bed compatibility, admission windows, variable domains and non-negativity, expansion budget, shared first-stage decisions, expected objective calculation, and preservation of the Stage 1 objective.

The validation notebook reports that all 12 checks passed for each of the five budget cases. It also independently reconciles 15 scenario-level objective calculations.

The models are solved with HiGHS using a configured relative MIP gap of 0.1%. Solver optimal termination must be interpreted in the context of this configured tolerance; it is not a claim of mathematically exact global optimality.

## Repository structure

```text
01-hospital-capacity-optimization/
├── data/
│   ├── raw/
│   │   ├── bed_capacity.csv
│   │   ├── bed_compatibility.csv
│   │   ├── daily_resources.csv
│   │   ├── patient_demand.csv
│   │   └── patient_groups.csv
│   └── processed/
├── notebooks/
│   ├── 01_hospital_data_setup.ipynb
│   ├── 02_deterministic_hospital_optimization.ipynb
│   ├── 03_integrated_capacity_expansion.ipynb
│   ├── 04_stochastic_hospital_optimization.ipynb
│   ├── 05_stochastic_model_validation.ipynb
│   └── 06_results_comparison_and_insights.ipynb
├── reports/
├── results/
│   ├── figures/
│   └── tables/
├── src/
└── tests/
```

## Tools and technologies

- Python and Jupyter Notebook
- pandas and NumPy
- Pyomo
- HiGHS
- Matplotlib

## How to run

1. Clone or download the repository.
2. Install Python and the required packages.
3. Open the project in Jupyter Notebook or JupyterLab.
4. Run notebooks in numerical order, beginning with data setup.
5. The notebooks expect the project under the user's `Documents/optimization-portfolio` directory. If stored elsewhere, update `PROJECT_DIR`.
6. Run Notebook 05 after the stochastic optimization notebook.
7. Run Notebook 06 after the preceding notebooks have generated the result tables.

A typical package installation command is:

```bash
pip install pandas numpy matplotlib pyomo highspy jupyter
```

The exact environment and solver installation may vary by operating system.

## Limitations

1. **Synthetic data:** Demand, capacity, costs, penalties, and resource assumptions are hypothetical.
2. **Scenario construction:** Demand scenarios use fixed multipliers and are not fitted to historical hospital data.
3. **Simplified nursing capacity:** Nursing is represented as aggregate hours per day; qualifications, shifts, rostering, and skill mix are not modelled.
4. **Simplified clinical detail:** The models do not represent full clinical pathways, disease severity transitions, individual patient outcomes, or all real-world admission priorities.
5. **Illustrative expansion costs:** Expansion costs are hypothetical and applied over the 13-day planning horizon.
6. **Penalty weights:** Objective coefficients are illustrative trade-off weights, not monetary valuations or measures of clinical utility.
7. **Scenario recourse:** The stochastic model assumes operational decisions can respond after the demand scenario is realized.
8. **Separate stress test:** The high-demand resilience experiment is a distinct analysis and is not directly comparable to the expected stochastic objective.

## Skills demonstrated

- Mathematical modelling and mixed-integer optimization
- Deterministic and stochastic optimization
- Two-stage capacity planning
- Resource allocation under constraints
- Scenario and budget sensitivity analysis
- Model validation and objective reconciliation
- Python data analysis and visualization
- Communicating quantitative results and modelling limitations

## Conclusion

This project demonstrates an optimization workflow for hospital capacity planning, progressing from deterministic patient admission to capacity expansion under uncertain demand. It highlights trade-offs among local admissions, transfers, waiting, investment, and unmet demand, while using independent validation to check stochastic solutions.

The models are educational decision-support prototypes based on synthetic assumptions. Applying this approach to a real hospital would require validated operational data, clinical input, locally appropriate constraints, and further verification.
