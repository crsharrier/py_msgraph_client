# MicrosoftGraphList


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
**display_name** | **str** | The displayable title of the list. | [optional] 
**list** | [**MicrosoftGraphListInfo**](MicrosoftGraphListInfo.md) |  | [optional] 
**sharepoint_ids** | [**MicrosoftGraphSharepointIds**](MicrosoftGraphSharepointIds.md) |  | [optional] 
**system** | **Dict[str, object]** |  | [optional] 
**columns** | [**List[MicrosoftGraphColumnDefinition]**](MicrosoftGraphColumnDefinition.md) | The collection of field definitions for this list. | [optional] 
**content_types** | [**List[MicrosoftGraphContentType]**](MicrosoftGraphContentType.md) | The collection of content types present in this list. | [optional] 
**drive** | [**MicrosoftGraphDrive**](MicrosoftGraphDrive.md) |  | [optional] 
**items** | [**List[MicrosoftGraphListItem]**](MicrosoftGraphListItem.md) | All items contained in the list. | [optional] 
**operations** | [**List[MicrosoftGraphRichLongRunningOperation]**](MicrosoftGraphRichLongRunningOperation.md) | The collection of long-running operations on the list. | [optional] 
**subscriptions** | [**List[MicrosoftGraphSubscription]**](MicrosoftGraphSubscription.md) | The set of subscriptions on the list. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_list import MicrosoftGraphList

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphList from a JSON string
microsoft_graph_list_instance = MicrosoftGraphList.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphList.to_json())

# convert the object into a dict
microsoft_graph_list_dict = microsoft_graph_list_instance.to_dict()
# create an instance of MicrosoftGraphList from a dict
microsoft_graph_list_from_dict = MicrosoftGraphList.from_dict(microsoft_graph_list_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


