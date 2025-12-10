# MicrosoftGraphPendingOperations


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pending_content_update** | [**MicrosoftGraphPendingContentUpdate**](MicrosoftGraphPendingContentUpdate.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_pending_operations import MicrosoftGraphPendingOperations

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphPendingOperations from a JSON string
microsoft_graph_pending_operations_instance = MicrosoftGraphPendingOperations.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphPendingOperations.to_json())

# convert the object into a dict
microsoft_graph_pending_operations_dict = microsoft_graph_pending_operations_instance.to_dict()
# create an instance of MicrosoftGraphPendingOperations from a dict
microsoft_graph_pending_operations_from_dict = MicrosoftGraphPendingOperations.from_dict(microsoft_graph_pending_operations_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


