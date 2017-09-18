# Specification for Project Configuration

A project contains all the components required to configure and run a system of systems model.  The components are in decreasing order of dependency:

- model run list
- sos model list
- sector model list
- scenario set list
- narrative set list
- region set list
- interval set list
- units

The project folder structure should look something like this:

```
/nismod2
  /config
    project.yml
    /sector_models
      energy_demand.yml
      energy_supply.yml
    /sos_models
      energy.yml
    /model_runs
      20170918_energy.yml
  /data
    /intervals
      # Columns: id, start_hour, end_hour
      hourly.csv
      annual.csv
    /interventions
      # Keys: name, capital_cost, lifetime, capacity, location, custom attributes
      energy_demand.yml
    /narratives
    /regions
      lad.shp
    /scenarios
      # Columns: timestep, region, interval, value
      population_high.csv
    units.yml
```
The `project.yml` file contains all metadata and a record of the contents of the configuration and data folders.


## Project File

An example of a fully populated `project.yml` file:
```yaml
scenario_sets:
- name: population
  description: The annual change in UK population
narrative_sets:
- name: technology
  description: Defines the rate and nature of technological change
- name: governance
  description: Defines the nature of governance and influence upon decisions
region_sets:
- name: lad
  description: Local authority districts for the UK
  filename: lad.csv
interval_sets:
- name: hourly
  description: The 8760 hours in the year named by hour
  filename: hourly.csv
- name: annual
  description: One annual timestep, used for aggregate yearly data
  filename: annual.csv
units: user_units.txt # Pint config file
scenario_data:
- name: High Population (ONS)
  description: The High ONS Forecast for UK population out to 2050
  filename: population_high.csv
  scenario_set: population
  spatial_resolution: lad
  temporal_resolution: annual
  units: people
- name: Low Population (ONS)
  description: The Low ONS Forecast for UK population out to 2050
  filename: population_low.csv
  scenario_set: population
  spatial_resolution: lad
  temporal_resolution: annual
  units: people
```
Note that the contents of the `project.yml` file is mainly to contain meta data which describes the contents of the data folder.

We may wish to divide up the `project.yml` file to reflect the requirements to CRUD the various elements of the file, without having to read in and write out the whole file whenever a change is made to an individual element?

## Configuring a project

The process of configuring a model commences from the bottom up, from atomic components to more complex composites of these components.

Prior to defining models or loading data, there are a small number of project level specifications:

- specify project folder/data connection (could be implicit in current folder location)
- define scenario sets e.g. population, economic growth, climate ([Use Case 3](./use_cases#use-case-3-manage-scenario-sets))
- define narrative sets e.g. governance, technology ([Use Case 5](./use_cases#use-case-5-manage-narrative-sets))

## Managing Project Data

Project level data is required by all other elements that make up a system-of-systems model.

Strictly speaking, only the definition of scenario sets are required for configuration of sector model input and outputs, but data is required at runtime.

- [add scenario data](./use_cases#use-case-4-manage-scenarios)
- [add spatial resolution data](./use_cases#use-case-8-manage-resolution-sets)
- [add temporal resolution data](./use_cases#use-case-8-manage-resolution-sets)

## Model-specific project configuration

From the main project page, the GUI should allow users to CRUD:
- [sector models](./use_cases#use-case-10-black_large_square-manage-sector-models-ocean)
- [sos models](./use_cases#use-case-12-black_large_square-manage-sosmodels-ocean)
- [model runs](./use_cases#use-case-13-white_large_square-manage-model-runs-ocean)

## Managing Sector Model Configuration

The process of adding a sector model follows the order shown below:
- model name
- path wrapper
- class name
- [manage inputs and outputs](./use_cases#use-case-15-manage-inputs-outputs)
- [manage parameters](./use_cases#use-case-11-manage-parameter-configurations)
- [define interventions](./use_cases#use-case-9-manage-interventions)
- initial conditions ()
- system (historical interventions)

The addition of a sector model should create the file e.g. `energy_demand.yml` in the `/config/sector_models/` folder.

An example sector model configurationfile:
```yaml
name: energy_demand
description: Computes the energy demand of the UK population for each timestep
path: ../../models/energy_demand/run.py
classname: EnergyDemandWrapper
inputs:
- name: population
  spatial_resolution: lad
  temporal_resolution: annual
  units: people
outputs:
- name: gas_demand
  spatial_resolution: lad
  temporal_resolution: hourly
  units: GWh
parameters:
- name: assump_diff_floorarea_pp
  description: Difference in floor area per person in end year compared to base year
  absolute_range: (0.5, 2)
  suggested_range: (0.5, 2)
  default_value: 1
  units: percentage
interventions:
- filename: energy_demand.yml
```

## Model Run
- timesteps
- decision module
- [add narrative data](./use_cases#use-case-6-manage-narratives)