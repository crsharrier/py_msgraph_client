# MicrosoftGraphDriveItem


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**created_by** | [**MicrosoftGraphIdentitySet**](MicrosoftGraphIdentitySet.md) |  | [optional] 
**created_date_time** | **datetime** | Date and time of item creation. Read-only. | [optional] 
**description** | **str** | Provides a user-visible description of the item. Optional. | [optional] 
**e_tag** | **str** | ETag for the item. Read-only. | [optional] 
**last_modified_by** | [**MicrosoftGraphIdentitySet**](MicrosoftGraphIdentitySet.md) |  | [optional] 
**last_modified_date_time** | **datetime** | Date and time the item was last modified. Read-only. | [optional] 
**name** | **str** | The name of the item. Read-write. | [optional] 
**parent_reference** | [**MicrosoftGraphItemReference**](MicrosoftGraphItemReference.md) |  | [optional] 
**web_url** | **str** | URL that either displays the resource in the browser (for Office file formats), or is a direct link to the file (for other formats). Read-only. | [optional] 
**created_by_user** | [**MicrosoftGraphUser**](MicrosoftGraphUser.md) |  | [optional] 
**last_modified_by_user** | [**MicrosoftGraphUser**](MicrosoftGraphUser.md) |  | [optional] 
**audio** | [**MicrosoftGraphAudio**](MicrosoftGraphAudio.md) |  | [optional] 
**bundle** | [**MicrosoftGraphBundle**](MicrosoftGraphBundle.md) |  | [optional] 
**content** | **str** | The content stream, if the item represents a file. | [optional] 
**c_tag** | **str** | An eTag for the content of the item. This eTag isn&#39;t changed if only the metadata is changed. Note This property isn&#39;t returned if the item is a folder. Read-only. | [optional] 
**deleted** | [**MicrosoftGraphDeleted**](MicrosoftGraphDeleted.md) |  | [optional] 
**file** | [**MicrosoftGraphFile**](MicrosoftGraphFile.md) |  | [optional] 
**file_system_info** | [**MicrosoftGraphFileSystemInfo**](MicrosoftGraphFileSystemInfo.md) |  | [optional] 
**folder** | [**MicrosoftGraphFolder**](MicrosoftGraphFolder.md) |  | [optional] 
**image** | [**MicrosoftGraphImage**](MicrosoftGraphImage.md) |  | [optional] 
**location** | [**MicrosoftGraphGeoCoordinates**](MicrosoftGraphGeoCoordinates.md) |  | [optional] 
**malware** | [**MicrosoftGraphMalware**](MicrosoftGraphMalware.md) |  | [optional] 
**package** | [**MicrosoftGraphPackage**](MicrosoftGraphPackage.md) |  | [optional] 
**pending_operations** | [**MicrosoftGraphPendingOperations**](MicrosoftGraphPendingOperations.md) |  | [optional] 
**photo** | [**MicrosoftGraphPhoto**](MicrosoftGraphPhoto.md) |  | [optional] 
**publication** | [**MicrosoftGraphPublicationFacet**](MicrosoftGraphPublicationFacet.md) |  | [optional] 
**remote_item** | [**MicrosoftGraphRemoteItem**](MicrosoftGraphRemoteItem.md) |  | [optional] 
**root** | **Dict[str, object]** |  | [optional] 
**search_result** | [**MicrosoftGraphSearchResult**](MicrosoftGraphSearchResult.md) |  | [optional] 
**shared** | [**MicrosoftGraphShared**](MicrosoftGraphShared.md) |  | [optional] 
**sharepoint_ids** | [**MicrosoftGraphSharepointIds**](MicrosoftGraphSharepointIds.md) |  | [optional] 
**size** | **float** | Size of the item in bytes. Read-only. | [optional] 
**special_folder** | [**MicrosoftGraphSpecialFolder**](MicrosoftGraphSpecialFolder.md) |  | [optional] 
**video** | [**MicrosoftGraphVideo**](MicrosoftGraphVideo.md) |  | [optional] 
**web_dav_url** | **str** | WebDAV compatible URL for the item. | [optional] 
**analytics** | [**MicrosoftGraphItemAnalytics**](MicrosoftGraphItemAnalytics.md) |  | [optional] 
**children** | [**List[MicrosoftGraphDriveItem]**](MicrosoftGraphDriveItem.md) | Collection containing Item objects for the immediate children of Item. Only items representing folders have children. Read-only. Nullable. | [optional] 
**list_item** | [**MicrosoftGraphListItem**](MicrosoftGraphListItem.md) |  | [optional] 
**permissions** | [**List[MicrosoftGraphPermission]**](MicrosoftGraphPermission.md) | The set of permissions for the item. Read-only. Nullable. | [optional] 
**retention_label** | [**MicrosoftGraphItemRetentionLabel**](MicrosoftGraphItemRetentionLabel.md) |  | [optional] 
**subscriptions** | [**List[MicrosoftGraphSubscription]**](MicrosoftGraphSubscription.md) | The set of subscriptions on the item. Only supported on the root of a drive. | [optional] 
**thumbnails** | [**List[MicrosoftGraphThumbnailSet]**](MicrosoftGraphThumbnailSet.md) | Collection of thumbnailSet objects associated with the item. For more information, see getting thumbnails. Read-only. Nullable. | [optional] 
**versions** | [**List[MicrosoftGraphDriveItemVersion]**](MicrosoftGraphDriveItemVersion.md) | The list of previous versions of the item. For more info, see getting previous versions. Read-only. Nullable. | [optional] 
**workbook** | [**MicrosoftGraphWorkbook**](MicrosoftGraphWorkbook.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_drive_item import MicrosoftGraphDriveItem

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphDriveItem from a JSON string
microsoft_graph_drive_item_instance = MicrosoftGraphDriveItem.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphDriveItem.to_json())

# convert the object into a dict
microsoft_graph_drive_item_dict = microsoft_graph_drive_item_instance.to_dict()
# create an instance of MicrosoftGraphDriveItem from a dict
microsoft_graph_drive_item_from_dict = MicrosoftGraphDriveItem.from_dict(microsoft_graph_drive_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


