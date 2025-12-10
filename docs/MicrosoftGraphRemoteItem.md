# MicrosoftGraphRemoteItem


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**created_by** | [**MicrosoftGraphIdentitySet**](MicrosoftGraphIdentitySet.md) |  | [optional] 
**created_date_time** | **datetime** | Date and time of item creation. Read-only. | [optional] 
**file** | [**MicrosoftGraphFile**](MicrosoftGraphFile.md) |  | [optional] 
**file_system_info** | [**MicrosoftGraphFileSystemInfo**](MicrosoftGraphFileSystemInfo.md) |  | [optional] 
**folder** | [**MicrosoftGraphFolder**](MicrosoftGraphFolder.md) |  | [optional] 
**id** | **str** | Unique identifier for the remote item in its drive. Read-only. | [optional] 
**image** | [**MicrosoftGraphImage**](MicrosoftGraphImage.md) |  | [optional] 
**last_modified_by** | [**MicrosoftGraphIdentitySet**](MicrosoftGraphIdentitySet.md) |  | [optional] 
**last_modified_date_time** | **datetime** | Date and time the item was last modified. Read-only. | [optional] 
**name** | **str** | Optional. Filename of the remote item. Read-only. | [optional] 
**package** | [**MicrosoftGraphPackage**](MicrosoftGraphPackage.md) |  | [optional] 
**parent_reference** | [**MicrosoftGraphItemReference**](MicrosoftGraphItemReference.md) |  | [optional] 
**shared** | [**MicrosoftGraphShared**](MicrosoftGraphShared.md) |  | [optional] 
**sharepoint_ids** | [**MicrosoftGraphSharepointIds**](MicrosoftGraphSharepointIds.md) |  | [optional] 
**size** | **float** | Size of the remote item. Read-only. | [optional] 
**special_folder** | [**MicrosoftGraphSpecialFolder**](MicrosoftGraphSpecialFolder.md) |  | [optional] 
**video** | [**MicrosoftGraphVideo**](MicrosoftGraphVideo.md) |  | [optional] 
**web_dav_url** | **str** | DAV compatible URL for the item. | [optional] 
**web_url** | **str** | URL that displays the resource in the browser. Read-only. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_remote_item import MicrosoftGraphRemoteItem

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphRemoteItem from a JSON string
microsoft_graph_remote_item_instance = MicrosoftGraphRemoteItem.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphRemoteItem.to_json())

# convert the object into a dict
microsoft_graph_remote_item_dict = microsoft_graph_remote_item_instance.to_dict()
# create an instance of MicrosoftGraphRemoteItem from a dict
microsoft_graph_remote_item_from_dict = MicrosoftGraphRemoteItem.from_dict(microsoft_graph_remote_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


