# MicrosoftGraphDriveItemUploadableProperties


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**description** | **str** | Provides a user-visible description of the item. Read-write. Only on OneDrive Personal. | [optional] 
**drive_item_source** | [**MicrosoftGraphDriveItemSource**](MicrosoftGraphDriveItemSource.md) |  | [optional] 
**file_size** | **float** | Provides an expected file size to perform a quota check before uploading. Only on OneDrive Personal. | [optional] 
**file_system_info** | [**MicrosoftGraphFileSystemInfo**](MicrosoftGraphFileSystemInfo.md) |  | [optional] 
**media_source** | [**MicrosoftGraphMediaSource**](MicrosoftGraphMediaSource.md) |  | [optional] 
**name** | **str** | The name of the item (filename and extension). Read-write. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_drive_item_uploadable_properties import MicrosoftGraphDriveItemUploadableProperties

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphDriveItemUploadableProperties from a JSON string
microsoft_graph_drive_item_uploadable_properties_instance = MicrosoftGraphDriveItemUploadableProperties.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphDriveItemUploadableProperties.to_json())

# convert the object into a dict
microsoft_graph_drive_item_uploadable_properties_dict = microsoft_graph_drive_item_uploadable_properties_instance.to_dict()
# create an instance of MicrosoftGraphDriveItemUploadableProperties from a dict
microsoft_graph_drive_item_uploadable_properties_from_dict = MicrosoftGraphDriveItemUploadableProperties.from_dict(microsoft_graph_drive_item_uploadable_properties_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


