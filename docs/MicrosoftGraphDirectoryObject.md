# MicrosoftGraphDirectoryObject


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**deleted_date_time** | **datetime** | Date and time when this object was deleted. Always null when the object hasn&#39;t been deleted. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_directory_object import MicrosoftGraphDirectoryObject

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphDirectoryObject from a JSON string
microsoft_graph_directory_object_instance = MicrosoftGraphDirectoryObject.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphDirectoryObject.to_json())

# convert the object into a dict
microsoft_graph_directory_object_dict = microsoft_graph_directory_object_instance.to_dict()
# create an instance of MicrosoftGraphDirectoryObject from a dict
microsoft_graph_directory_object_from_dict = MicrosoftGraphDirectoryObject.from_dict(microsoft_graph_directory_object_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


