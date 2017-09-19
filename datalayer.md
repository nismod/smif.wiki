# Design of the data layer

```python
read_sos_model_runs(): list(ModelRun)
write_sos_model_run(ModelRun)

read_sos_models(): list(SosModel)
write_sos_model(SosModel)

read_sos_model_dependencies(id)
write_sos_model_dependencies(sos_model_id, data)

read_sector_models(): list(SectorModel)
read_sector_model(sector_model_id)
write_sector_model(SectorModel)

read_sector_model_inputs(id)
read_sector_model_outputs(id)
read_sector_model_parameters(id)
read_sector_model_interventions(id)
read_sector_model_initial_conditions(id)

write_sector_model_inputs(sector_model_id, data)
write_sector_model_outputs(sector_model_id, data)
write_sector_model_parameters(sector_model_id, data)
write_sector_model_interventions(sector_model_id, data)
write_sector_model_initial_conditions(sector_model_id, data)

read_region_sets()
read_region_set_data(region_set_id)
read_interval_sets()
read_interval_set_data(interval_set_id)
read_units()

write_region_set(data)
write_interval_set(data)
write_units(data)

read_scenario_sets(): list(ScenarioSet)
read_scenarios(scenario_set_id): list(Scenario)
read_scenario_data(scenario_id): data

write_scenario_sets(data)
write_scenario_metadata(metadata)
write_scenario_data(scenario_set_id, data)

read_narrative_sets(): list(NarrativeSet)
read_narratives(narrative_set_id): list(Narrative)
read_narrative_data(narrative_id): data

write_narrative_sets(data)
write_narrative_metadata(metadata)
write_narrative_data(narrative_set_id, data)
```