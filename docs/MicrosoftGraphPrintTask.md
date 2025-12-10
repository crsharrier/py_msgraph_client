# MicrosoftGraphPrintTask


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**parent_url** | **str** | The URL for the print entity that triggered this task. For example, https://graph.microsoft.com/v1.0/print/printers/{printerId}/jobs/{jobId}. Read-only. | [optional] 
**status** | [**MicrosoftGraphPrintTaskStatus**](MicrosoftGraphPrintTaskStatus.md) |  | [optional] 
**definition** | [**MicrosoftGraphPrintTaskDefinition**](MicrosoftGraphPrintTaskDefinition.md) |  | [optional] 
**trigger** | [**MicrosoftGraphPrintTaskTrigger**](MicrosoftGraphPrintTaskTrigger.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_print_task import MicrosoftGraphPrintTask

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphPrintTask from a JSON string
microsoft_graph_print_task_instance = MicrosoftGraphPrintTask.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphPrintTask.to_json())

# convert the object into a dict
microsoft_graph_print_task_dict = microsoft_graph_print_task_instance.to_dict()
# create an instance of MicrosoftGraphPrintTask from a dict
microsoft_graph_print_task_from_dict = MicrosoftGraphPrintTask.from_dict(microsoft_graph_print_task_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


