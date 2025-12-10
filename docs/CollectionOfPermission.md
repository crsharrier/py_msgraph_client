# CollectionOfPermission


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**value** | [**List[MicrosoftGraphPermission]**](MicrosoftGraphPermission.md) |  | [optional] 
**odata_next_link** | **str** |  | [optional] 

## Example

```python
from msgraph_client.generated.models.collection_of_permission import CollectionOfPermission

# TODO update the JSON string below
json = "{}"
# create an instance of CollectionOfPermission from a JSON string
collection_of_permission_instance = CollectionOfPermission.from_json(json)
# print the JSON string representation of the object
print(CollectionOfPermission.to_json())

# convert the object into a dict
collection_of_permission_dict = collection_of_permission_instance.to_dict()
# create an instance of CollectionOfPermission from a dict
collection_of_permission_from_dict = CollectionOfPermission.from_dict(collection_of_permission_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


