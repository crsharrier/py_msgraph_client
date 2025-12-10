# CollectionOfListItem


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**value** | [**List[MicrosoftGraphListItem]**](MicrosoftGraphListItem.md) |  | [optional] 
**odata_next_link** | **str** |  | [optional] 
**odata_delta_link** | **str** |  | [optional] 

## Example

```python
from msgraph_client.generated.models.collection_of_list_item import CollectionOfListItem

# TODO update the JSON string below
json = "{}"
# create an instance of CollectionOfListItem from a JSON string
collection_of_list_item_instance = CollectionOfListItem.from_json(json)
# print the JSON string representation of the object
print(CollectionOfListItem.to_json())

# convert the object into a dict
collection_of_list_item_dict = collection_of_list_item_instance.to_dict()
# create an instance of CollectionOfListItem from a dict
collection_of_list_item_from_dict = CollectionOfListItem.from_dict(collection_of_list_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


