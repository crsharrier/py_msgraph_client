# MicrosoftGraphOperation


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**created_date_time** | **datetime** | The start time of the operation. | [optional] 
**last_action_date_time** | **datetime** | The time of the last action of the operation. | [optional] 
**status** | [**MicrosoftGraphOperationStatus**](MicrosoftGraphOperationStatus.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_operation import MicrosoftGraphOperation

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphOperation from a JSON string
microsoft_graph_operation_instance = MicrosoftGraphOperation.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphOperation.to_json())

# convert the object into a dict
microsoft_graph_operation_dict = microsoft_graph_operation_instance.to_dict()
# create an instance of MicrosoftGraphOperation from a dict
microsoft_graph_operation_from_dict = MicrosoftGraphOperation.from_dict(microsoft_graph_operation_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


