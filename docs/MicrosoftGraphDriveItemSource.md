# MicrosoftGraphDriveItemSource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**application** | [**MicrosoftGraphDriveItemSourceApplication**](MicrosoftGraphDriveItemSourceApplication.md) |  | [optional] 
**external_id** | **str** | The external identifier for the drive item from the source. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_drive_item_source import MicrosoftGraphDriveItemSource

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphDriveItemSource from a JSON string
microsoft_graph_drive_item_source_instance = MicrosoftGraphDriveItemSource.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphDriveItemSource.to_json())

# convert the object into a dict
microsoft_graph_drive_item_source_dict = microsoft_graph_drive_item_source_instance.to_dict()
# create an instance of MicrosoftGraphDriveItemSource from a dict
microsoft_graph_drive_item_source_from_dict = MicrosoftGraphDriveItemSource.from_dict(microsoft_graph_drive_item_source_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


