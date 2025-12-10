# CollectionOfDriveItem1


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**value** | [**List[MicrosoftGraphDriveItem]**](MicrosoftGraphDriveItem.md) |  | [optional] 
**odata_next_link** | **str** |  | [optional] 

## Example

```python
from msgraph_client.generated.models.collection_of_drive_item1 import CollectionOfDriveItem1

# TODO update the JSON string below
json = "{}"
# create an instance of CollectionOfDriveItem1 from a JSON string
collection_of_drive_item1_instance = CollectionOfDriveItem1.from_json(json)
# print the JSON string representation of the object
print(CollectionOfDriveItem1.to_json())

# convert the object into a dict
collection_of_drive_item1_dict = collection_of_drive_item1_instance.to_dict()
# create an instance of CollectionOfDriveItem1 from a dict
collection_of_drive_item1_from_dict = CollectionOfDriveItem1.from_dict(collection_of_drive_item1_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


