# MicrosoftGraphPrintTaskStatus


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**description** | **str** | A human-readable description of the current processing state of the printTask. | [optional] 
**state** | [**MicrosoftGraphPrintTaskProcessingState**](MicrosoftGraphPrintTaskProcessingState.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_print_task_status import MicrosoftGraphPrintTaskStatus

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphPrintTaskStatus from a JSON string
microsoft_graph_print_task_status_instance = MicrosoftGraphPrintTaskStatus.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphPrintTaskStatus.to_json())

# convert the object into a dict
microsoft_graph_print_task_status_dict = microsoft_graph_print_task_status_instance.to_dict()
# create an instance of MicrosoftGraphPrintTaskStatus from a dict
microsoft_graph_print_task_status_from_dict = MicrosoftGraphPrintTaskStatus.from_dict(microsoft_graph_print_task_status_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


