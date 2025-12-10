# CollectionOfContentType


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**value** | [**List[MicrosoftGraphContentType]**](MicrosoftGraphContentType.md) |  | [optional] 
**odata_next_link** | **str** |  | [optional] 

## Example

```python
from msgraph_client.generated.models.collection_of_content_type import CollectionOfContentType

# TODO update the JSON string below
json = "{}"
# create an instance of CollectionOfContentType from a JSON string
collection_of_content_type_instance = CollectionOfContentType.from_json(json)
# print the JSON string representation of the object
print(CollectionOfContentType.to_json())

# convert the object into a dict
collection_of_content_type_dict = collection_of_content_type_instance.to_dict()
# create an instance of CollectionOfContentType from a dict
collection_of_content_type_from_dict = CollectionOfContentType.from_dict(collection_of_content_type_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


