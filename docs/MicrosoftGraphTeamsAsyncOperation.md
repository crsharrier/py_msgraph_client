# MicrosoftGraphTeamsAsyncOperation


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**attempts_count** | **float** | Number of times the operation was attempted before being marked successful or failed. | [optional] 
**created_date_time** | **datetime** | Time when the operation was created. | [optional] 
**error** | [**MicrosoftGraphOperationError**](MicrosoftGraphOperationError.md) |  | [optional] 
**last_action_date_time** | **datetime** | Time when the async operation was last updated. | [optional] 
**operation_type** | [**MicrosoftGraphTeamsAsyncOperationType**](MicrosoftGraphTeamsAsyncOperationType.md) |  | [optional] 
**status** | [**MicrosoftGraphTeamsAsyncOperationStatus**](MicrosoftGraphTeamsAsyncOperationStatus.md) |  | [optional] 
**target_resource_id** | **str** | The ID of the object that&#39;s created or modified as result of this async operation, typically a team. | [optional] 
**target_resource_location** | **str** | The location of the object that&#39;s created or modified as result of this async operation. This URL should be treated as an opaque value and not parsed into its component paths. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_teams_async_operation import MicrosoftGraphTeamsAsyncOperation

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphTeamsAsyncOperation from a JSON string
microsoft_graph_teams_async_operation_instance = MicrosoftGraphTeamsAsyncOperation.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphTeamsAsyncOperation.to_json())

# convert the object into a dict
microsoft_graph_teams_async_operation_dict = microsoft_graph_teams_async_operation_instance.to_dict()
# create an instance of MicrosoftGraphTeamsAsyncOperation from a dict
microsoft_graph_teams_async_operation_from_dict = MicrosoftGraphTeamsAsyncOperation.from_dict(microsoft_graph_teams_async_operation_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


