# Use Cases

## Contents

- [Actors](./use_cases#actors)
- [Configuring Models](./use_cases#configuring-models)
- [Configure a Model Run](./use_cases#configure-a-model-run)
- [Run a Model Run](./use_cases#run-a-model-run)
- [Analyse Results](./use_cases#analyse-model-results)
- [Decisions](./use_cases#decisions)

## Actors

Note that actors are different from users. As smif is research software,
the primary users are 'researchers', but the roles in relation to smif
that researchers play can be rather different, hence why there is no
generic 'researcher' actor

### Primary Actors
- Modeller - an infrastructure simulation model developer 
             with high technical skills
- Analyst - an expert user of the model results
- Public - a member of the public
- Database administrator - the administrator of the modelling database

### Secondary Actors
- Database - stores configuration data, parameter data, scenarios etc.

## Configuring Models

### Open Questions

- How do we manage simulation model versions from the interface?

### Use Cases

#### Title: Configure a single infrastructure simulation model
#### Actor: Modeller
#### Description:
Each of the infrastructure simulation models needs to be configured so that it
can be run by *smif*. Models are wrapped using the SectorModel class which
exposes initialise and simulate methods. 
Models have input and output parameters, 
each of which have spatial and temporal resolutions definitions stored in the 
interval and region registers.
#### Scenario:
1. Actor navigates to model configuration interface page
2. As no models have been defined yet, empty state screen displays instructions
on how to add a new model
3. Actor presses the "+" button to add a new model configuration
4. "Add model" form is displayed with entries for model name, 
e.g. `energy_supply` the path to the model wrapper 
e.g. `/models/energy_supply/run.py`, 
chooses from the classname e.g. `EnergySupplyWrapper`,
and the model configuration directory.
5. Actor enters information and clicks "Save"
6. Model configuration is saved to «data store»
7. Interface returns focus to model configuration interface page now displaying
added model configuration

#### Title: Edit an existing infrastructure simulation model configuration
#### Actor: Modeller
#### Scenario:
1. Actor navigates to model configuration interface page
2. A list of model configurations are displayed
3. Actor clicks on the configuration she wishes to edit
4. "Edit model configuration" form is displayed with entries for various 
   attributes.
5. Actor edits the entries and clicks "Save changes"
6. Interface returns focus to model configuration interface page

## Configure a Model Run

#### Title: Configure a model run from scratch with a pre-configured SoSModel
#### Actor: Modeller
#### Description:
The model run configuration is where all meta data associated with selecting
scenarios, timesteps, narratives, and system-of-system models are stored.
#### Scenario:
1. Actor navigates to the model run screen
2. Actor creates a new model run configuration
3. Interface notifies Actor to enter a unique name for the model run
4. First, Actor chooses from a list of time steps which define the years
for which the model will run
4. Actor chooses to add an existing SoSModel configuration,
 selecting the model name e.g. `energy_and_water` from a list of pre-configured SoSModels
 5. As the SoSModel has been pre-configured, all meta-data regarding model inputs and outputs already exists for each of the sector models
 6. For all pre-defined inputs which do not match to a data source (either an
 external data source or another model output), a visual warning is raised
 5. Actor chooses to add scenario data for the input parameter
 `electricity_demand`. Actor clicks the `electricity_demand` input logo,
 and a dialogue pops up displaying the choices to link to model output, or to
 external data source. 
 6. Actor chooses external data source.
 7. External data source dialogue enables Actor to select the file or 
 database table, and the relevant spatial and temporal resolution.
 8. If the spatial and temporal resolution definitions do not yet exist, 
 these are requested or imported into the model configuration.
 9. Now that the configuration is complete, the Actor clicks the 'Save'
 button and the model run configuration is added to the Model Run list.

#### Extension: Configure a new model run from an existing model run
1. Actor navigates to the model run screen
2. Actor creates a new model run configuration, checking a tick box 
   indicating that she wishes to copy an existing configuration
3. Interface notifies Actor to choose an existing configuration
4. Actor selects from a list of model run configurations, 
   with a helpful preview of the model run contents displayed in a sidebar 
   when a model run is selected
5. Actor confirms selection with a button click
6. New model run is created
7. Interface notifies Actor to enter a unique name for the model run
8. Research is able to edit the configuration and save/cancel the changes.

## Run a Model Run

#### Title: Run a multi-model simulation model run
#### Actor: Modeller
#### Scenario:
1. Actor selects a model run configuration, a sidebar shows a visual 
   preview of the configuration
2. Actor reviews model run configuration
3. Actor presses the "submit run" button
4. Pop-up notifies Actor that model run has been submitted
5. A results placeholder which links to the model run is added to results 
   interface
6. When the model run is complete, Actor receives notification that 
   results are ready

## Analyse Model Results

#### Title: Check the value of a results parameter for a recent model run
#### Actor: Modeller
#### Scenario:
1. Actor navigates to results viewer interface
2. Actor clicks "view results by parameter type" 
3. Actor selects parameter from drop down menu
3. Actor selects filter for 'recent runs'
4. Interface displays parameter values for previous 5 model runs

#### Title: Compare the result of two model runs
#### Actor: Analyst
#### Scenario:
1. Analyst navigates to results viewer interface
2. 

#### Title: View results for a recent model run
#### Actor: Modeller
#### Precondition: 
Actor is on the model run page and a successfully completed model run 
exists in the model run list
#### Scenario:
1. Actor navigates to the successfully completed model run in the list
2. Actor clicks the model run in the list, highlighting the run
3. Some meta data pops up in the sidebar displaying e.g. run time, model config
4. Actor clicks the activated "View Results for Model Run" button
5. Results overview dashboard for model run is displayed

## Scenarios

A scenario is a source of data which is used to manage uncertainties beyond the
control of a decision maker. For all practical purposes, models treat scenarios
as a source of input parameter values. As with other data sources, scenarios
have a spatial and temporal resolution.

### Use Cases

#### Title: Import new scenario data to the scenario database from a flat file
#### Actor: Modeller
#### Scenario:
1. Actor navigates to the data management page
2. The list of existing scenarios is displayed
3. Actor clicks the 'import data' button, system displaying an import dialogue
4. Actor selects a csv file containing value, position and time data
5. Actor selects relevant metadata including appropriate spatial and temporal
resolutions
#### Extensions:

## Decisions

#### Title: Define a pre-specified planning strategy
#### Actor: Modeller
#### Scenario:
1. Actor navigates to planning interface
2. Actor creates a new empty pre-specified planning strategy and enters 
   a unique name and description
3. Actor selects each of the sectors in turn, and drags an intervention 
   from the list populated by the sector models into a timeline and onto an 
   available location
4. Once the Actor is happy with the configuration of the pre-specified 
   planning strategy over time and space, she saves the planning strategy
#### Extension: No interventions are defined
1. {as above}
2. Interface doesn't let Actor create a new planning strategy and displays 
   a warning message saying that no interventions have been defined.

#### Title: Pre-specified planning
#### Actor: Decision Manager
#### Scenario:
1.

#### Title: Rule-based approach is selected, but no rules are defined
#### Actor: Decision Manager
#### Scenario:
1. 

## Defining Interventions

An Intervention is a possible investment which has a name, a number of 
required attributes, including `capital cost`, `economic_lifetime`, `capacity` 
and `operational_life`; other attributes and `location`, but no build date.

#### Title: Import interventions to a sector model from a yaml file
#### Actor: Modeller
#### Scenario:
1. Actor navigates to the intervention manager screen
2. Actor selects sector model for which she wishes to specify interventions
3. Actor clicks "import interventions" button, dialogue asks Actor to
select a file, (dialogue filters to *.yaml, *.yml files).
4. Actor selects one or more yaml files and clicks "import" button.
   Dialogue box closes.
5. Interventions are imported and appear in intervention list.
#### Extentions: one or more interventions already exist in list
1-4 as above.

5. Dialogue box displays list of duplicate interventions.
   Selecting a duplicate from the list highlighting attributes which differ


#### Title: Add an intervention to a sector model with no interventions
#### Actor: Modeller
#### Description:
An Intervention is a possible investment which has a name, a number of 
required attributes, including capital cost, economic_lifetime, capacity 
and operational_life; other attributes and a location, but no build date.
#### Scenario:
1. Actor navigates to the intervention manager screen
2. Actor selects sector model for which she wishes to specify interventions
3. Empty state shows that no interventions have been defined yet
4. Actor clicks "Add New Intervention" button and a form is displayed with 
   required intervention attributes, and a list of commonly used intervention 
   attributes ordered by 'popularity'
5. New attributes can be added to the form, or one of the suggested attributes
   chosen.
6. After making changes, Actor clicks 'save' and the intervention is added 
to the intervention list

#### Title: Edit an existing intervention for a sector model
#### Actor: Modeller
#### Scenario:
1. Actor navigates to the intervention manager screen
2. Actor selects sector model for which she wishes to specify interventions
3. List of existing interventions is displayed
4. Actor selects the intervention for which she wishes to edit the 
   attributes
5. Intervention form is displayed with save, cancel buttons
6. After editing, saving or cancelling, any changes are reflected in 
   intervention list

#### Title: Add an intervention to a sector model with existing interventions
#### Actor: Modeller
#### Scenario:
1. Actor navigates to the intervention manager screen
2. Actor selects sector model for which she wishes to specify 
   interventions
3. List of existing interventions is displayed
4. Actor clicks "Add New Intervention" button and a form is displayed with 
   required intervention attributes, and a list of commonly used intervention 
   attributes ordered by 'popularity'

#### Title: Use rules to add a list of interventions
#### Actor: Modeller
#### Scenario:
1. 



# Notes

Title: 
Actor: 
Scenario:

Extensions:
(when things go wrong)

Precondition: (what must be true to begin this use case)

Postcondition:
Stakeholders:
Technology list:
Scope:
Level: