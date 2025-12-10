# MicrosoftGraphPrintTaskTrigger


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**event** | [**MicrosoftGraphPrintEvent**](MicrosoftGraphPrintEvent.md) |  | [optional] 
**definition** | [**MicrosoftGraphPrintTaskDefinition**](MicrosoftGraphPrintTaskDefinition.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_print_task_trigger import MicrosoftGraphPrintTaskTrigger

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphPrintTaskTrigger from a JSON string
microsoft_graph_print_task_trigger_instance = MicrosoftGraphPrintTaskTrigger.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphPrintTaskTrigger.to_json())

# convert the object into a dict
microsoft_graph_print_task_trigger_dict = microsoft_graph_print_task_trigger_instance.to_dict()
# create an instance of MicrosoftGraphPrintTaskTrigger from a dict
microsoft_graph_print_task_trigger_from_dict = MicrosoftGraphPrintTaskTrigger.from_dict(microsoft_graph_print_task_trigger_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


