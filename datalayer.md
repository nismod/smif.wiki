# Design of the data layer

```python
read_projects()
read_project_configuration(id)

read_sos_model_runs()
read_sos_model_run_configuration(sos_model_run_id)
read_sos_model_run_results(sos_model_run_id)
read_sos_model_run_results_iteration(sos_model_run_id, iter_id)

read_sos_models()
read_sos_model_configuration(id)

read_sector_models()
read_sector_model_configuration(id)

read_region_sets()
read_region_set_data(id)
read_interval_sets()
read_interval_set_data(id)
read_units()

read_scenario_sets()
read_scenarios(scenario_set_id): list(scenario_id)
read_scenario_metadata(scenario_id): metadata
read_scenario_data(scenario_id): data

read_narrative_sets()
read_narratives(narrative_set_id): list(narrative_id)
read_narrative_metadata(narrative_id): metadata
read_narrative_data(narrative_id): data

write_project(data)

write_scenario_sets(data)
write_scenario_metadata(metadata)
write_scenario_data(scenario_set_id, data)

write_narrative_sets(data)
write_narrative_metadata(metadata)
write_narrative_data(narrative_set_id, data)

write_region_set(data)
write_interval_set(data)
write_units(data)

write_sector_model(data)

write_sos_model(data)

write_sos_model_run(data)
write_sos_model_run_results(sos_model_run_id, iteration_id, data)
```

# Implementation
```
write_sector_model_inputs(sector_model_id, data)
write_sector_model_outputs(sector_model_id, data)
write_sector_model_parameters(sector_model_id, data)
write_sector_model_interventions(sector_model_id, data)
write_sector_model_initial_conditions(sector_model_id, data)
write_sos_model_dependencies(sos_model_id, data)
read_sector_model_inputs(id)
read_sector_model_outputs(id)
read_sector_model_parameters(id)
read_sector_model_interventions(id)
read_sector_model_initial_conditions(id)
read_sos_model_dependencies(id)
```