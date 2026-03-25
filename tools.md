# MicroGridsPy Suite Tools

This document provides a detailed catalog of the tools that make up the MicroGridsPy Suite. It is designed to help users understand, at a broad level, what each repository does, how it is implemented, what inputs and outputs it expects, and where it sits in the overall workflow.

## At A Glance

| Tool | Main goal | Broad method | Main outputs | Placeholder link |
| --- | --- | --- | --- | --- |
| LV Distribution Topology | Design and screen LV network layouts | Heuristics + power flow + reinforcement optimization | Poles, lines, served/unserved users, PF diagnostics | `https://github.com/SESAM-Polimi/LV-Distribution-Topology-Streamlit` |
| RAMP Demand Simulation | Generate realistic electricity demand profiles | Bottom-up stochastic simulation | Minute and hourly load series | `https://github.com/SESAM-Polimi/RAMP-Streamlit` |
| PVGIS Resource Assessment | Build renewable resource and production inputs | PVGIS API + PV/wind conversion models | TMY data, PV output, wind output | `https://github.com/SESAM-Polimi/PVGIS-Streamlit` |
| MicroGridsPy Planning | Optimize mini-grid design and operation at planning level | Mathematical optimization | Optimal capacities, dispatch, costs, KPIs | `https://github.com/MicroGridsPy/MicroGridsPy` |
| Dispatch Simulation Module | Refine planning outputs with operational detail | Dispatch simulation and control logic | Strategy comparison, degradation-aware dispatch, operational KPIs | release link coming soon |

## 1. LV Distribution Topology

**Repository folder:** `SESAM-LV-Distribution-Topology-Streamlit`  
**Repository link:** `https://github.com/SESAM-Polimi/LV-Distribution-Topology-Streamlit`

### Goal

This tool supports the early design of **low-voltage distribution networks** for mini-grid and rural electrification contexts. Its role is to translate settlement geometry into a candidate network layout and to identify which buildings are realistically connected through LV infrastructure.

### Why it matters in the suite

Electrification planning is not only about generation sizing. Before demand and supply can be modelled properly, planners often need to decide:

- where the network should physically extend
- which users are grouped into the grid-served system
- which sparse or isolated clusters may be better assigned to stand-alone systems

This tool provides that first physical screening layer.

### Broad workflow

1. Upload **building locations** and, optionally, **road data**.
2. Generate candidate poles through either road-based placement or free placement.
3. Associate buildings to poles under distance and capacity heuristics.
4. Build a radial LV layout using a **Minimum Spanning Tree (MST)**.
5. Optionally leave small isolated clusters unserved.
6. Run a **single-snapshot power flow** validation.
7. If needed, run **fixed-topology reinforcement optimization** on existing lines.
8. Export the resulting network and diagnostics.

### Implementation notes

The repository is implemented as a **Streamlit application** with a three-step interface:

- `Grid Topology`
- `Grid Validation`
- `Grid Reinforcement`

Core implementation elements visible in the codebase include:

- geometric and heuristic topology generation
- network routing through MST logic
- electrical validation using **PyPSA**
- optional use of line catalogs and per-line metadata
- reinforcement optimization that upgrades line thermal capacity without rerouting the network

The design is intentionally lightweight and screening-oriented rather than a full detailed engineering package.

### Main inputs

- Building point data
- Optional road geometries
- Pole spacing and connection-radius settings
- User-per-pole limits
- Optional line-type catalogs
- Building metadata and category load profiles for the power-flow stage

### Main outputs

- Pole nodes
- LV line geometry
- Served versus standalone candidate buildings
- Association tables between buildings and poles
- Voltage and loading diagnostics
- Reinforcement summaries and upgraded-line outputs
- GeoJSON and CSV files for downstream use

### Best used when

- settlement geometry matters
- the boundary between grid-served and stand-alone users is still open
- a quick but explainable LV design screen is needed before optimization

### Downstream connections

Outputs from this tool can inform:

- **RAMP Demand Simulation**, by defining the connected user set
- **MicroGridsPy Planning**, by shaping the demand boundary and investment context
- later **power flow** or network post-processing work

## 2. RAMP Demand Simulation

**Repository folder:** `SESAM_RAMP-Streamlit`  
**Repository link:** `https://github.com/SESAM-Polimi/RAMP-Streamlit`

### Goal

This tool generates **high-resolution electricity demand profiles** using the RAMP framework. It is designed for contexts where demand cannot be approximated well with a simple deterministic load curve and where user behaviour, appliance usage, and stochastic variability matter.

### Why it matters in the suite

Mini-grid planning quality depends heavily on how demand is represented. A flat or overly simplified demand series can distort:

- generator sizing
- battery sizing
- renewable penetration estimates
- dispatch results
- reliability and cost outcomes

This tool introduces a richer representation of demand while remaining accessible through a guided interface.

### Broad workflow

1. Build full RAMP-compatible inputs directly in the interface or prepare them externally.
2. Define the synthetic-year structure through seasons and optional week classes.
3. Upload one or more full RAMP Excel input files depending on the archetype configuration.
4. Run the stochastic simulation engine.
5. Inspect minute-scale or aggregated daily profiles.
6. Export planning-ready profiles in CSV form.

### Application structure

The app has three main pages:

- **Inputs Editor**
  Build full RAMP Excel templates with categories, appliances, and timing assumptions directly in the UI.
- **RAMP Simulation**
  Configure temporal archetypes and run the full stochastic demand simulation workflow.
- **SSA Archetypes**
  Generate one-year hourly demand profiles from predefined rural archetypes when appliance-level inputs are unavailable.

### Implementation notes

The repository is implemented in **Python + Streamlit** and wraps the RAMP engine through an app-specific workflow layer. The codebase includes:

- schema handling for RAMP-compatible inputs
- utilities for compiling Excel templates
- simulation orchestration logic
- archetype-based demand generation for SSA contexts
- export utilities for aggregated and per-category profiles

The tool supports both detailed appliance-driven modelling and faster archetype-driven scenario building.

### Main inputs

- Full RAMP Excel files
- User category definitions
- Appliance data and timing windows
- Seasonal structure
- Weekly differentiation choices
- SSA user-tier composition, school counts, and health-facility counts

### Main outputs

- `profile_aggregated.csv`
- `profile_aggregated_hourly.csv`
- per-category RAMP demand profiles
- SSA aggregated hourly profiles
- SSA category-level profiles

### Best used when

- demand uncertainty and variability are important
- high temporal resolution matters
- appliance-level bottom-up logic is preferable to static load assumptions
- archetype-based demand estimation is needed for data-scarce case studies

### Downstream connections

This tool primarily feeds:

- **MicroGridsPy Planning**, through hourly demand CSVs
- dispatch or operational studies that require realistic chronological load data
- network studies when category-level loads need to be assigned spatially

## 3. PVGIS Resource Assessment

**Repository folder:** `PVGIS-Streamlit-App`  
**Repository link:** `https://github.com/SESAM-Polimi/PVGIS-Streamlit`

### Goal

This tool characterizes **solar and wind resources** and converts them into hourly technology output series suitable for planning studies.

### Why it matters in the suite

Planning models need resource inputs that are both site-specific and consistent with technology assumptions. This repository fills that gap by combining:

- automated **PVGIS TMY retrieval**
- solar performance calculations
- wind performance calculations from turbine power curves
- transparent plots and exportable tables

It reduces the friction of moving from location coordinates to model-ready renewable input data.

### Broad workflow

1. Select a site by coordinates or map interaction.
2. Download **PVGIS Typical Meteorological Year (TMY)** hourly data.
3. Inspect solar and wind resource diagnostics.
4. Define a PV system and simulate hourly PV output.
5. Select or upload a wind turbine power curve and simulate hourly wind output.
6. Export raw and processed tables in a ZIP archive.

### Implementation notes

The repository is a **Streamlit application** with a workflow sidebar that includes:

- `Location`
- `Solar PV`
- `Wind Turbine`
- `Hydro Power` placeholder
- `Export`

Core implementation elements include:

- a PVGIS client for TMY retrieval
- solar modelling functions
- wind modelling functions
- turbine-library management
- power-curve parsing
- summary and export utilities

The app is designed to remain transparent and educational rather than hiding the assumptions behind black-box outputs.

### Main inputs

- Latitude and longitude
- UTC offset
- PV system geometry and thermal parameters
- Turbine geometry and drivetrain settings
- Built-in or uploaded wind turbine power curves
- Surface roughness assumptions

### Main outputs

- Raw PVGIS TMY hourly dataset
- Hourly PV production
- Hourly wind production
- Monthly and daily summary metrics
- Export ZIP with CSV tables

### Best used when

- a planner needs quick renewable inputs from a globally available data source
- early feasibility or pre-feasibility studies are being assembled
- standardized resource series are needed before optimization

### Downstream connections

This tool mainly feeds:

- **MicroGridsPy Planning**, through resource availability or production-ready series
- any comparative renewable assessment workflow
- teaching and pre-feasibility analysis workflows

## 4. MicroGridsPy Planning

**Repository folder:** `microgridspy-planning`  
**Repository link:** `https://github.com/MicroGridsPy/MicroGridsPy`

### Goal

This is the **core planning and optimization model** of the suite. It identifies the least-cost energy system design for a mini-grid or weak-grid context under the selected technical, economic, and policy assumptions.

### Why it matters in the suite

The other tools prepare the problem. This repository solves it.

It is the module where demand, resource, component, and policy inputs come together to determine:

- technology sizing
- dispatch behaviour at planning level
- total system cost
- emissions and renewable penetration
- reliability and lost-load outcomes
- long-term investment strategy in multi-year studies

### Broad workflow

1. Create or open a project.
2. Configure the model structure through `Project Setup`.
3. Generate the correct templates for the chosen formulation and technologies.
4. Load and validate data in `Data Audit and Visualization`.
5. Solve the optimization model in `Optimization`.
6. Explore and export the outputs in `Results`.

### Application structure

The Streamlit interface is organized into four main pages:

- **Project Setup**
  Configures formulation, horizon, uncertainty, technologies, and constraints.
- **Data Audit and Visualization**
  Loads the canonical dataset, checks required inputs, and visualizes time series and optional curves.
- **Optimization**
  Builds the mathematical model and solves it with **HiGHS** or **Gurobi**.
- **Results**
  Displays sizing, dispatch, costs, emissions, KPIs, scenario-level outputs, and export options.

### Implementation notes

This repository is broader than a UI wrapper. It contains a structured modelling stack with:

- a **canonical data pipeline**
- formulation-specific model modules for:
  - variables
  - constraints
  - objective
  - parameters
  - sets
- input and export utilities
- visualization modules
- test projects and automated tests

The repository explicitly distinguishes between:

- **typical-year** and **multi-year** formulations
- shared data loading logic
- formulation-specific optimization algebra

The `docs/DATA_CONTRACT.md` file is especially important because it defines the canonical `xarray.Dataset` interface used between the data pipeline and the optimization model.

### Main modelling features

- Typical-year planning
- Multi-year planning
- Scenario-weighted uncertainty
- Capacity expansion
- Optional grid connection
- Optional grid export
- Renewable sizing
- Battery sizing and degradation-related logic
- Generator sizing with optional partial-load efficiency curves
- Lost-load penalties and renewable penetration constraints
- Carbon-cost and land-use constraints
- Continuous and discrete investment options

### Main inputs

- `formulation.json`
- `load_demand.csv`
- `resource_availability.csv`
- `renewables.yaml`
- `battery.yaml`
- `generator.yaml`
- `generator_efficiency_curve.csv`
- optional grid-related files such as:
  - `grid.yaml`
  - `grid_import_price.csv`
  - `grid_export_price.csv`
  - `grid_availability.csv`

### Main outputs

- Optimal installed capacities
- Dispatch and energy-balance plots
- Cost and cash-flow summaries
- Reliability and emissions indicators
- Scenario-specific operational summaries
- Export bundles in CSV and Excel form

### Best used when

- demand and resource inputs are already available
- least-cost sizing is the main question
- scenario analysis or long-horizon planning is needed
- the study requires traceable and reproducible project structures

### Downstream connections

Planning outputs can feed:

- detailed **dispatch simulation**
- reporting and techno-economic comparison
- follow-up grid or operational assessments

## 5. Dispatch Simulation Module

**Repository folder:** not present in this local suite folder  
**Repository link:** release link coming soon

### Goal

The dispatch simulation layer is intended to refine planning results with more explicit operational logic. In the broader MicroGridsPy ecosystem description, this module is used to compare alternative control and dispatch strategies such as:

- load-following
- cycle-charging
- inverter-level or component-level operational rules
- degradation-aware operation

### Current documentation status

Based on the repositories available in this workspace, this module is **not currently included here as a local repository**. It should therefore be referenced as a:

- work in progress addition to the suite hub
- future repository release in the organization
- downstream analysis layer

Note: the **dispatch strategy simulation tool is currently a work in progress and will be released soon**.

### Expected role in workflow

It would normally sit **after** the planning optimization stage and would use an already-sized system as input, focusing on operational realism rather than investment optimization.

## Suggested Reading Order For New Users

If someone lands on the suite for the first time, the recommended reading and usage order is:

1. Read the suite overview in `README.md`.
2. Use this file to identify the correct tool for the task.
3. Start with **LV Distribution Topology** if the network boundary is still unknown.
4. Start with **RAMP** and **PVGIS** if demand and resource characterization are the next missing inputs.
5. Move to **MicroGridsPy Planning** once the main inputs are ready.
6. Use the **Dispatch Simulation Module** later if a more detailed operational layer is available.

## Placeholder Links To Replace

Replace the placeholders below with the final organization links:

- `https://github.com/SESAM-Polimi/LV-Distribution-Topology-Streamlit`
- `https://github.com/SESAM-Polimi/RAMP-Streamlit`
- `https://github.com/SESAM-Polimi/PVGIS-Streamlit`
- `https://github.com/MicroGridsPy/MicroGridsPy`
- Dispatch simulation tool link to be added upon release
