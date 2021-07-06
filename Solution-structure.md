The solution uses folders to group related functionality. Here is a brief explanation of what each folder does.

## Camunda

The Camunda folder contains all the interaction with the Camunda workflow engine. Entities outside of this folder should not call Camunda directly.

Folders inside the Camunda folder matches the endpoints on Camunda's REST API.

The AllVariables type contains all the variables available to Camunda in the workflow process. A variable of this type is used to pass the values to the workflow engine when calling the REST endpoints.

## Tasks

The Tasks folder contains a function for each Service Task in the BPMN diagram. The Workers.DoTask function calls these functions when instructed by the workflow engine to do so.

Task functions should be idempotent i.e. they should have the same result even if executed more than once.

## Tests
## UI
## Workers