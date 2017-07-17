# Use Cases

See - [Actors](./actors#actors) for a list of actors

## Contents

- [Configuring Models](./use_cases#configuring-models)
- [Configuring a System-of-Systems Model](./use_cases#configure-a-system-of-system-model-sosmodel)
- [Configure a Model Run](./use_cases#configure-a-model-run)
- [Run a Model Run](./use_cases#run-a-model-run)
- [Analyse Results](./use_cases#analyse-model-results)
- [Decisions](./use_cases#decisions)
- [Defining Interventions](./use_cases#defining-interventions)

## Run

### Use Case 1: :house: Run an Analysis :cloud:

#### Primary Actor: Modeller
#### Level: Summary
#### Main Success Scenario:
1. Modeller **configures an infrastructure simulation model**
2. Modeller **configures a system-of-systems model**
3. Modeller **sets up a model run**
4. Some time later, Modeller **performs a model run**
5. Modeller **analyses results**

## Configuring Models

### Usage Narrative: Configuring an energy supply model

Harpreet is an energy modeller who wishes to couple the energy supply 
simulation model she is developing with an existing water supply model. She
wants to investigate the resilience of the electricity system
to constraints on water abstractions during drought events. Harpreet has
written a wrapper for her model executable using the `smif.SectorModel` class 
and identified one key input to the model (`electricity_demand`) and 
two key outputs (`water_demand`, `unmet_demand`).
Harpreet also writes a spatial and a temporal resolution definition file
which apply to all inputs and outputs.

Harpreet logs onto the «system» and navigates to her project. She chooses to 
create a new model configuration, which she names `es_resilience`. She then
directs the system to her wrapper file,
registers the spatial and temporal resolutions with the gazateer and uploads
the data.
She then adds the inputs and outputs, associating each of them with the spatial
and temporal resolutions uploaded previously. She checks the visual
representation of her model configuration and notes the one input and two
outputs detailed on the diagram. Hovering her mouse over, she can view the
meta-data associated with the input and outputs. She adds some notes to her 
configuration, and sets the model version to match that of the model 
from her version control system.

### Open Questions

- How do we manage simulation model versions from the interface?

### Use Case 1: :black_large_square: Configure an infrastructure simulation model :ocean:
#### Actor: Modeller
#### Level: User goal
#### Description:
Each of the infrastructure simulation models needs to be configured so that it
can be run by *smif*. Models are wrapped using the SectorModel class which
exposes `initialise` and `simulate` methods. 
Models have input and output parameters, 
each of which have spatial and temporal resolutions definitions stored in the 
interval and region registers.
#### Scenario:
1. Actor navigates to simulation model configuration interface page
2. «system» displays a list of existing simulation model configurations
3. Actor adds a new simulation model configuration
4. Actor enters unique model name, the path to the model wrapper,
   and the model configuration directory.
5. «system» displays list of classnames in model wrapper
6. Actor chooses the classname from list
7. Actor saves simulation model configuration
8. «system» saves configuration to «database»
9. «system» returns focus to model configuration interface page now displaying
added model configuration

### Use Case 2: :black_large_square: Edit an existing infrastructure simulation model configuration :ocean:
#### Primary Actor: Modeller
#### Support Actor: Database
#### Level: User goal
#### Scenario:
1. Actor views the list of model configurations
1. Actor selects model configuration to edit
2. «system» requests configuration data from database
4. "Edit model configuration" form is displayed with entries for various 
   attributes.
5. Actor edits the entries and saves changes
#### Extensions:
1a. No model configurations exist
    «system» displays message saying that there are no existing configuratios
2a. Database connection error
    Resolve connection problems

[^Top](./use_cases#use-cases)

## Configure a System-of-system Model (SosModel)

A SosModel is a collection of simulation models with a requirement for
data input.

### Usage Narrative: Configuring a water energy resilience model

Chris, Harpreet's colleague, has finished work on the water supply model, and
has already configured it using the «system». He's now ready to define a new
system-of-systems model, which will couple the two simulation models together.

Chris logs into the «system» and selects the `water-energy-resilience` project.
He navigates to the SosModel configuration page and follows the instructions
shown as this is the first time he's configured a SosModel. The instructions
direct him to add a create a new SosModel configuration. Presented with a list 
of previously defined simulation models, he selects the energy model which was 
configured by his colleague Harpreet called `es_resilience`. He reviews the 
notes and description associated with the energy model and scans them for any 
particular issues Harpreet identified. 
He then selects his water model and confirms the additions to his SosModel 
project.

Now two models exist in the SosModel configuration, Chris needs to link the
model input and outputs to one another to define dependencies. He connects
the `water_demand` output from energy model to the `water_demand` input of the
water supply model. A «system» warning notifies Chris that he has connected
inputs and outputs with a different spatio-temporal resolution. Luckily,
Chris is prepared, and has written a function to cope with this which he wishes
to use instead of the default assumption of area weighting. He selects the
function and adds it to the configuration. Chris now selects the remaining
input to the energy model, `electricity demand`, and categorises its source as 
a scenario input. Then, he selects the `rainfall` input to the water supply
model and categorises its source as a scenario input. This will allow him to 
select multiple different scenarios when running this SosModel i.e. defer the
selection of the input parameters to the definition of the model run. Finally, 
Chris uploads the `electricity demand` scenario data, selects the spatial and 
temporal resolution already uploaded in the gazateer, and connects the data to 
the  energy model input of the same name.

Chris saves the SosModel configuration and goes for a cup of tea.

### Use Case 3: :black_large_square: Create a new SosModel :ocean:
#### Actor: Modeller
#### Scenario:
1. Actor navigates to SosModel configuration
2. «system» shows list of existing SosModel configurations
3. Actor creates a new SosModel
3. «system» displays a list of available simulation model configurations
4. Actor selects one or more simulation models from list
5. Actor can add or edit simulation model configurations as required
6. «system» provides list of all the model inputs required and the model 
   outputs produced by the SosModel (the collection of all outputs generated 
   by the simulation models)
7. Actor links the inputs and outputs between pairs of models, where relevant, 
   to define the data dependencies between the models
8. Actor defines custom spatio-temporal conversion functions along each of the
   dependencies, or accepts the default assumption of area weighting
9. The system computes the running order of the models suggested by the graph
   of dependencies and indicates where iteration will be necessary
10. When happy with the collection of simulation models in the SosModel, the
   defined dependencies, the running order, and the remaining inputs 
   and outputs, the Actor saves the configuration
11. The focus returns to the list of exsiting SosModel configurations, now
   displaying the newly created SosModel
#### Extensions:
4. a. There are no existing simulation model configurations
  
  1. «system» asks Actor to add a new SosModel configuration

4. b. The required simulatiom model configuration does not exist

  1. «system» asks Actor to add a new SosModel configuration

6. None of the simulatiom model configurations have inputs or outputs
  
  1. Edge case - no use for *smif* in this situation. Simulation model 
    configurations are invalid

9. Running order is infeasible
  
  1. Raise an error and return to linking of inputs and outputs step

10. Database connection fails and unable to save configuration
  
  1. Save configuration locally to text file

[^Top](./use_cases#use-cases)

### Use Case: :white_large_square: Create a new Model Run :ocean:
#### Scope: 
#### Trigger:
Actor chooses to create a new model run
#### Primary Actor: Modeller
#### Main Success Scenario:
1. «system» notifies Actor to enter a unique name for the model run
2. «system» adds timestamp of model run creation
3. «system» presents list of pre-configured SosModels
4. Actor chooses SosModel configuration from list
5. «system» writes Model Run to database
#### Extensions
4. No SosModel definitions have been configured

    1. **Configure a SosModel**


## :black_large_square: Configure a Model Run :ocean: 

### Use Case 4: Configure a Model Run
#### Primary Actor: Modeller
#### Supporting Actors: Database
#### Description:
The model run configuration is where all meta data associated with selecting
scenarios, timesteps, narratives, and system-of-system models are stored.
#### Main Success Scenario:
1. Actor navigates to the model run screen
2. Actor **creates a new model run**
3. Actor chooses from a list of time steps which define the years for which 
   the model will run
4. For all inputs to the SosModel which do not match to a data source 
   (either an external data source or another model output), «system» displays
   a warning
5. For each input parameter; Actor **provides data for input parameter**
6. Actor saves the model run configuration
7. «system» saves new configuration to the «database»
8. «system» adds displays configuration name and summary metadata in the 
   Model Run list

#### Extensions
2. Configure a new model run from an existing model run

    1. Actor **creates a new Model Run**, checking a tick box 
   indicating that she wishes to copy an existing Model Run
    2. «system» notifies Actor to choose an existing Model Run
    3. Actor selects from a list of model run configurations
    6. New model run is created on «system»
    7. «system» notifies Actor to enter a unique name for the model run
    8. Actor is able to edit the configuration and save/cancel the changes.
    9. «system» tags the model run with a warning symbol if it appears to 
    duplicate an existing model run 
    (nothing is different from the parent model run).


### Use Case: :white_large_square: Provide scenario data for input parameter :ocean:
#### Scope: 
Within a Model Run definition, any free-hanging input parameters in the 
chosen SosModel must be linked to scenario data
#### Primary Actor: Modeller
#### Main Success Scenario:
1. Actor chooses to add scenario data for the input parameter.
4. «system» displays list of available scenarios
5. Actor selects one of the scenarios
#### Extensions:
4. No scenarios have been defined

    1. «system» asks Actor to define scenario data sources

[^Top](./use_cases#use-cases)

## Run a Model Run

### Use Case 6: Run a model run
#### Primary Actor: Modeller
#### 
Scenario:
1. Actor selects a model run configuration, a sidebar shows a visual 
   preview of the configuration
2. Actor reviews model run configuration
3. Actor presses the "submit run" button
4. Pop-up notifies Actor that model run has been submitted
5. A results placeholder which links to the model run is added to results 
   interface
6. When the model run is complete, Actor receives notification that 
   results are ready

[^Top](./use_cases#use-cases)

## Analyse Model Results

### Use Case 7: Check the value of a results parameter for a recent model run
#### Actor: Modeller
#### Scenario:
1. Actor navigates to results viewer interface
2. Actor clicks "view results by parameter type" 
3. Actor selects parameter from drop down menu
3. Actor selects filter for 'recent runs'
4. Interface displays parameter values for previous 5 model runs

### Use Case 8: Compare the result of two model runs
#### Actor: Analyst
#### Scenario:
1. Analyst navigates to results viewer interface
2. 

#### Use Case 9: View results for a recent model run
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

[^Top](./use_cases#use-cases)

## Scenarios

A scenario is a source of data which is used to manage uncertainties beyond the
control of a decision maker. For all practical purposes, models treat scenarios
as a source of input parameter values. As with other data sources, scenarios
have a spatial and temporal resolution.

### Use Case 10: Import new scenario data to the scenario database from a flat file
#### Actor: Modeller
#### Scenario:
1. Actor navigates to the data management page
2. The list of existing scenarios is displayed
3. Actor clicks the 'import data' button, system displaying an import dialogue
4. Actor selects a csv file containing value, position and time data
5. Actor selects relevant metadata including appropriate spatial and temporal
resolutions

[^Top](./use_cases#use-cases)

## Decisions

### Use Case 11: Define a pre-specified planning strategy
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

[^Top](./use_cases#use-cases)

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

[^Top](./use_cases#use-cases)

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