# MicrosoftGraphDrive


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
**drive_type** | **str** | Describes the type of drive represented by this resource. OneDrive personal drives return personal. OneDrive for Business returns business. SharePoint document libraries return documentLibrary. Read-only. | [optional] 
**owner** | [**MicrosoftGraphIdentitySet**](MicrosoftGraphIdentitySet.md) |  | [optional] 
**quota** | [**MicrosoftGraphQuota**](MicrosoftGraphQuota.md) |  | [optional] 
**share_point_ids** | [**MicrosoftGraphSharepointIds**](MicrosoftGraphSharepointIds.md) |  | [optional] 
**system** | **Dict[str, object]** |  | [optional] 
**bundles** | [**List[MicrosoftGraphDriveItem]**](MicrosoftGraphDriveItem.md) | Collection of bundles (albums and multi-select-shared sets of items). Only in personal OneDrive. | [optional] 
**following** | [**List[MicrosoftGraphDriveItem]**](MicrosoftGraphDriveItem.md) | The list of items the user is following. Only in OneDrive for Business. | [optional] 
**items** | [**List[MicrosoftGraphDriveItem]**](MicrosoftGraphDriveItem.md) | All items contained in the drive. Read-only. Nullable. | [optional] 
**list** | [**MicrosoftGraphList**](MicrosoftGraphList.md) |  | [optional] 
**root** | [**MicrosoftGraphDriveItem**](MicrosoftGraphDriveItem.md) |  | [optional] 
**special** | [**List[MicrosoftGraphDriveItem]**](MicrosoftGraphDriveItem.md) | Collection of common folders available in OneDrive. Read-only. Nullable. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_drive import MicrosoftGraphDrive

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphDrive from a JSON string
microsoft_graph_drive_instance = MicrosoftGraphDrive.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphDrive.to_json())

# convert the object into a dict
microsoft_graph_drive_dict = microsoft_graph_drive_instance.to_dict()
# create an instance of MicrosoftGraphDrive from a dict
microsoft_graph_drive_from_dict = MicrosoftGraphDrive.from_dict(microsoft_graph_drive_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


