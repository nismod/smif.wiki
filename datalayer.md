# Design of the data layer

```python
read_projects()
read_project(id)

read_model_runs()
read_model_run(model_run_id)
read_model_run_results(model_run_id)
read_model_run_results_iteration(model_run_id, iter_id)

read_sos_models()
read_sos_model(id)
read_sos_model_dependencies(id)

read_sector_models()
read_sector_model(id)
read_sector_model_inputs(id)
read_sector_model_outputs(id)
read_sector_model_parameters(id)
read_sector_model_interventions(id)
read_sector_model_initial_conditions(id)

read_scenario_sets()
read_narrative_sets()
read_region_sets()
read_region_set_data(id)
read_interval_sets()
read_interval_set_data(id)
read_units()

read_scenarios(scenario_set_id)
read_scenario_data(id)
read_narratives(narrative_set_id)
read_narrative_data(id)

write_project(data): dict
write_scenario_sets(data): list
write_narrative_sets(data): list
write_scenario_data(scenario_set_id, data)
write_narrative_data(narrative_set_id, data)
write_region_set(data)
write_interval_set(data)
write_units(data)

write_sector_model(data): dict
write_sector_model_inputs(sector_model_id, data)
write_sector_model_outputs(sector_model_id, data)
write_sector_model_parameters(sector_model_id, data)
write_sector_model_interventions(sector_model_id, data)
write_sector_model_initial_conditions(sector_model_id, data)

write_sos_model(data): dict
write_sos_model_dependencies(sos_model_id, data)

write_model_run(data): dict
write_model_run_results(model_run_id, iteration_id, data)
```