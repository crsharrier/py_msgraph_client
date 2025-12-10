# MicrosoftGraphSharedDriveItem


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
**owner** | [**MicrosoftGraphIdentitySet**](MicrosoftGraphIdentitySet.md) |  | [optional] 
**drive_item** | [**MicrosoftGraphDriveItem**](MicrosoftGraphDriveItem.md) |  | [optional] 
**items** | [**List[MicrosoftGraphDriveItem]**](MicrosoftGraphDriveItem.md) | All driveItems contained in the sharing root. This collection cannot be enumerated. | [optional] 
**list** | [**MicrosoftGraphList**](MicrosoftGraphList.md) |  | [optional] 
**list_item** | [**MicrosoftGraphListItem**](MicrosoftGraphListItem.md) |  | [optional] 
**permission** | [**MicrosoftGraphPermission**](MicrosoftGraphPermission.md) |  | [optional] 
**root** | [**MicrosoftGraphDriveItem**](MicrosoftGraphDriveItem.md) |  | [optional] 
**site** | [**MicrosoftGraphSite**](MicrosoftGraphSite.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_shared_drive_item import MicrosoftGraphSharedDriveItem

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphSharedDriveItem from a JSON string
microsoft_graph_shared_drive_item_instance = MicrosoftGraphSharedDriveItem.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphSharedDriveItem.to_json())

# convert the object into a dict
microsoft_graph_shared_drive_item_dict = microsoft_graph_shared_drive_item_instance.to_dict()
# create an instance of MicrosoftGraphSharedDriveItem from a dict
microsoft_graph_shared_drive_item_from_dict = MicrosoftGraphSharedDriveItem.from_dict(microsoft_graph_shared_drive_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


