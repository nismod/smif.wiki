# User stories

Focus on the intent. Express one need.

## Template

__As a__
__I want__
__So that__

See - [Actors](./actors#actors) for a list of actors used in this document

## Scenarios

__As a__ modeller 
__I want__ to select a different scenario
__So that__ I can see how my model performs

__As an__ analyst
__I want__ to view scenario data
__So that__ I can assess the input assumptions

__As a__ modeller
__I want__ to import scenario data
__So that__ I can run my model under new assumptions

__As a__ modeller
__I want__ to import scenario data
__So that__ I can run my model in isolation from other models

__As an__ analyst
__I want__ a unique scenario code (e.g. `hi-hot-AB-29`) to be understandable or explained
__So that__ I can easily select the scenario I wish to run

__As an__ analyst
__I want__ to explore the range of scenarios dimensions visually
__So that__ it is easier to understand the range of uncertainty portrayed across the scenarios

__As a__ modeller
__I want__ to define a scenario model batch process
__So that__ I can transform high level scenario data into low-level sector data

## Database

__As a__ database administrator
__I want__ to define user groups
__So that__ I can prevent unauthorised access to security sensitive spatial data

__As a__ modeller
__I want__ to save my model configuration to the database
__So that__ I can retrieve it in the future

__As an__ analyst
__I want__ to identify the versions of models used to generate results
__So that__ I can match changes in model code to changes in model results


## Provenance

__As an__ analyst
__I want__ to compare model inputs and results between model runs
__So that__ I can understand why and how model results differ

## Configuration

__As a__ modeller
__I want__ to configure my simulation model
__So that__ I can use it in multiple different system-of-system model

__As a__ modeller
__I want__ to configure a system-of-system model
__So that__ I can reuse my SosModel in multiple model runs

__As a__ modeller
__I want__ the system to tell me if the models require input parameter data which is not yet provided
__So that__ it is easier to provide a SosModel with the correct data

__As a__ modeller
__I want__ to associate a SosModel input with a Scenario Set
__So that__ I can choose between scenarios when defining a model run

## Decisions

__As a__ modeller
__I want__ to define a pre-specified planning pipeline
__So that__ I can run a SosModel to see what happens

__As a__ modeller
__I want__ to define a set of planning rules
__So that__ I can run a SosModel to see what happens

__As a__ modeller
__I want__ to define an objective function and planning constraints
__So that__ I can run a SosModel to see what happens

__As a__ modeller
__I want__ use a multi-objective evolutionary algorithm
__So that__ I can to explore trade-offs between different portfolios of investments

__As a__ developer
__I want__ to view a log of optimisation interations
__So that__ I can debug my optimisation algorithm

__As a__ modeller
__I want__ to configure a decision manager with different algorithms
__So that__ I can explore the decision space of a system-of-systems model

__As a__ modeller
__I want__ to specify the spatial constraints on interventions
__So that__ I can create a realistic picture of where investments could take place

__As a__ modeller
__I want__ to model maximum build rates of technologies
__So that__ I can include realistic representation of the UK's human capacity to build out infrastructure

__As a__ decision manager
__I want__ to see a list of available interventions
__So that__ I can pick one or more to make up into a decision

__As a__ decision manager
__I want__ to run a SosModel in a decision iteration
__So that__ I can see the effect of my choice of interventions

__As a__ decision manager
__I want__ access model results for previous decision iteration
__So that__ I can choose the best next action to test

__As a__ decision manager
__I want__ to collate historical interventions and new actions
__So that__ I can determine the current post-decision state of the system

__As a__ decision manager
__I want__ to specify different iteration/timestep permutations to run the SosModel
__So that__ I can implement different algorithms to make decisions
