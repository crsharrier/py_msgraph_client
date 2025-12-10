# MicrosoftGraphOnenoteOperation


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**created_date_time** | **datetime** | The start time of the operation. | [optional] 
**last_action_date_time** | **datetime** | The time of the last action of the operation. | [optional] 
**status** | [**MicrosoftGraphOperationStatus**](MicrosoftGraphOperationStatus.md) |  | [optional] 
**error** | [**MicrosoftGraphOnenoteOperationError**](MicrosoftGraphOnenoteOperationError.md) |  | [optional] 
**percent_complete** | **str** | The operation percent complete if the operation is still in running status. | [optional] 
**resource_id** | **str** | The resource id. | [optional] 
**resource_location** | **str** | The resource URI for the object. For example, the resource URI for a copied page or section. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_onenote_operation import MicrosoftGraphOnenoteOperation

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphOnenoteOperation from a JSON string
microsoft_graph_onenote_operation_instance = MicrosoftGraphOnenoteOperation.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphOnenoteOperation.to_json())

# convert the object into a dict
microsoft_graph_onenote_operation_dict = microsoft_graph_onenote_operation_instance.to_dict()
# create an instance of MicrosoftGraphOnenoteOperation from a dict
microsoft_graph_onenote_operation_from_dict = MicrosoftGraphOnenoteOperation.from_dict(microsoft_graph_onenote_operation_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


