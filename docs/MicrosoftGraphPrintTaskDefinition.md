# MicrosoftGraphPrintTaskDefinition


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**created_by** | [**MicrosoftGraphAppIdentity**](MicrosoftGraphAppIdentity.md) |  | [optional] 
**display_name** | **str** | The name of the printTaskDefinition. | [optional] 
**tasks** | [**List[MicrosoftGraphPrintTask]**](MicrosoftGraphPrintTask.md) | A list of tasks that have been created based on this definition. The list includes currently running tasks and recently completed tasks. Read-only. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_print_task_definition import MicrosoftGraphPrintTaskDefinition

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphPrintTaskDefinition from a JSON string
microsoft_graph_print_task_definition_instance = MicrosoftGraphPrintTaskDefinition.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphPrintTaskDefinition.to_json())

# convert the object into a dict
microsoft_graph_print_task_definition_dict = microsoft_graph_print_task_definition_instance.to_dict()
# create an instance of MicrosoftGraphPrintTaskDefinition from a dict
microsoft_graph_print_task_definition_from_dict = MicrosoftGraphPrintTaskDefinition.from_dict(microsoft_graph_print_task_definition_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


