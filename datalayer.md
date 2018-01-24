# Design of the data layer

## Public API - DataHandle requirements on behalf of SimulationModel

```python
read_parameters(modelrun_name, model_name): dict(parameter_name: value for given modelrun_name)
read_scenario_data(scenario_name, parameter_name, spatial_resolution, temporal_resolution, timestep): numpy.ndarray
read_results(modelrun_name, model_name, output_name, spatial_resolution, temporal_resolution, timestep=None, modelset_iteration=None, decision_iteration=None): numpy.ndarray
write_results(modelrun_name, model_name, output_name, data, spatial_resolution, temporal_resolution, timestep=None, modelset_iteration=None, decision_iteration=None)
```

## Public API - smif requirements

```python
read_sos_model_runs(): list(ModelRun)
read_sos_model_run(model_run_name): ModelRun
write_sos_model_run(ModelRun)
update_sos_model_run(model_run_name, ModelRun)
delete_sos_model_run(ModelRun)

read_sos_models(): list(SosModel)
read_sos_model(sos_model_name)
write_sos_model(SosModel)
update_sos_model(sos_model_name, SosModel)

read_sector_models(): list(SectorModel)
read_sector_model(sector_model_name)
write_sector_model(SectorModel)
update_sector_model(sector_model_name, SectorModel)

read_region_definitions(): list(RegionSet)
read_region_definition_data(region_definition_name)
write_region_definition(region_definition)
update_region_definition(region_definition)

read_interval_definitions(): list(IntervalSet)
read_interval_definition_data(interval_definition_name)
write_interval_definition(interval_definition)
update_interval_definition(interval_definition)

read_unit_definitions()
write_unit_definition(UnitDefinition)

read_scenario_sets(): list(ScenarioSet)
read_scenario_set(): ScenarioSet
write_scenario_set(ScenarioSet)
update_scenario_set(scenario_set)

read_narrative_sets(): list(NarrativeSet)
read_narrative_set(narrative_set_name)
write_narrative_set(NarrativeSet)
update_narrative_set(narrative_set)

read_narratives(narrative_set_name): list(Narrative)
read_narrative_data(narrative_name): Narrative
write_narrative(Narrative)
update_narrative(narrative_name, Narrative)
```
