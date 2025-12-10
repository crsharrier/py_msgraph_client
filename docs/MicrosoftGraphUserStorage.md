# MicrosoftGraphUserStorage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**quota** | [**MicrosoftGraphUnifiedStorageQuota**](MicrosoftGraphUnifiedStorageQuota.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_user_storage import MicrosoftGraphUserStorage

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphUserStorage from a JSON string
microsoft_graph_user_storage_instance = MicrosoftGraphUserStorage.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphUserStorage.to_json())

# convert the object into a dict
microsoft_graph_user_storage_dict = microsoft_graph_user_storage_instance.to_dict()
# create an instance of MicrosoftGraphUserStorage from a dict
microsoft_graph_user_storage_from_dict = MicrosoftGraphUserStorage.from_dict(microsoft_graph_user_storage_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


