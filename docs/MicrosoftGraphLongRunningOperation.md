# MicrosoftGraphLongRunningOperation


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**created_date_time** | **datetime** | The start time of the operation. The timestamp type represents date and time information using ISO 8601 format and is always in UTC. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z. | [optional] 
**last_action_date_time** | **datetime** | The time of the last action in the operation. The timestamp type represents date and time information using ISO 8601 format and is always in UTC. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z. | [optional] 
**resource_location** | **str** | URI of the resource that the operation is performed on. | [optional] 
**status** | [**MicrosoftGraphLongRunningOperationStatus**](MicrosoftGraphLongRunningOperationStatus.md) |  | [optional] 
**status_detail** | **str** | Details about the status of the operation. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_long_running_operation import MicrosoftGraphLongRunningOperation

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphLongRunningOperation from a JSON string
microsoft_graph_long_running_operation_instance = MicrosoftGraphLongRunningOperation.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphLongRunningOperation.to_json())

# convert the object into a dict
microsoft_graph_long_running_operation_dict = microsoft_graph_long_running_operation_instance.to_dict()
# create an instance of MicrosoftGraphLongRunningOperation from a dict
microsoft_graph_long_running_operation_from_dict = MicrosoftGraphLongRunningOperation.from_dict(microsoft_graph_long_running_operation_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


