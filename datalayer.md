# Design of the data layer

## Public API - simulation model requirements

```python
read_scenario_data(scenario_name, timestep,
                   spatial_resolution,
                   temporal_resolution)
```

## Public API - smif requirements

```python
read_sos_model_runs(): list(ModelRun)
write_sos_model_run(ModelRun)

read_sos_models(): list(SosModel)
write_sos_model(SosModel)

read_sector_models(): list(SectorModel)
read_sector_model(sector_model_name)
write_sector_model(SectorModel)

read_region_sets(): list(RegionSet)
read_region_set_data(region_set_name)
read_interval_sets(): list(IntervalSet)
read_interval_set_data(interval_set_name)
read_units()

write_region_set(data)
write_interval_set(data)
write_units(data)

read_scenario_sets(): list(ScenarioSet)
read_scenarios(scenario_set_name): list(Scenario)
read_scenario_data(scenario_name): data

write_scenario_set(ScenarioSet)
write_scenario(Scenario)
write_scenario_data(scenario_name, data)

read_narrative_sets(): list(NarrativeSet)
read_narratives(narrative_set_name): list(Narrative)
read_narrative_data(narrative_name): data

write_narrative_set(NarrativeSet)
write_narrative(Narrative)
write_narrative_data(narrative_set_name, data)
```

## Implementation details (private methods)

```python
read_sector_model_inputs(name)
read_sector_model_outputs(name)
read_sector_model_parameters(name)
read_sector_model_interventions(name)
read_sector_model_initial_conditions(name)

write_sector_model_inputs(sector_model_name, data)
write_sector_model_outputs(sector_model_name, data)
write_sector_model_parameters(sector_model_name, data)
write_sector_model_interventions(sector_model_name, data)
write_sector_model_initial_conditions(sector_model_name, data)

read_sos_model_dependencies(name)
write_sos_model_dependencies(sos_model_name, data)
```