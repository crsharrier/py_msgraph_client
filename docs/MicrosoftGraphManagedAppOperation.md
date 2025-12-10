# MicrosoftGraphManagedAppOperation


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**display_name** | **str** | The operation name. | [optional] 
**last_modified_date_time** | **datetime** | The last time the app operation was modified. | [optional] 
**state** | **str** | The current state of the operation | [optional] 
**version** | **str** | Version of the entity. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_managed_app_operation import MicrosoftGraphManagedAppOperation

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphManagedAppOperation from a JSON string
microsoft_graph_managed_app_operation_instance = MicrosoftGraphManagedAppOperation.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphManagedAppOperation.to_json())

# convert the object into a dict
microsoft_graph_managed_app_operation_dict = microsoft_graph_managed_app_operation_instance.to_dict()
# create an instance of MicrosoftGraphManagedAppOperation from a dict
microsoft_graph_managed_app_operation_from_dict = MicrosoftGraphManagedAppOperation.from_dict(microsoft_graph_managed_app_operation_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


