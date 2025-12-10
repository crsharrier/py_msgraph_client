# CollectionOfDriveItem


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**value** | [**List[MicrosoftGraphDriveItem]**](MicrosoftGraphDriveItem.md) |  | [optional] 
**odata_next_link** | **str** |  | [optional] 
**odata_delta_link** | **str** |  | [optional] 

## Example

```python
from msgraph_client.generated.models.collection_of_drive_item import CollectionOfDriveItem

# TODO update the JSON string below
json = "{}"
# create an instance of CollectionOfDriveItem from a JSON string
collection_of_drive_item_instance = CollectionOfDriveItem.from_json(json)
# print the JSON string representation of the object
print(CollectionOfDriveItem.to_json())

# convert the object into a dict
collection_of_drive_item_dict = collection_of_drive_item_instance.to_dict()
# create an instance of CollectionOfDriveItem from a dict
collection_of_drive_item_from_dict = CollectionOfDriveItem.from_dict(collection_of_drive_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


