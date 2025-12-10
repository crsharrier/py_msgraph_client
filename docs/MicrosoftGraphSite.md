# MicrosoftGraphSite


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
**display_name** | **str** | The full title for the site. Read-only. | [optional] 
**error** | [**MicrosoftGraphPublicError**](MicrosoftGraphPublicError.md) |  | [optional] 
**is_personal_site** | **bool** | Identifies whether the site is personal or not. Read-only. | [optional] 
**root** | **Dict[str, object]** |  | [optional] 
**sharepoint_ids** | [**MicrosoftGraphSharepointIds**](MicrosoftGraphSharepointIds.md) |  | [optional] 
**site_collection** | [**MicrosoftGraphSiteCollection**](MicrosoftGraphSiteCollection.md) |  | [optional] 
**analytics** | [**MicrosoftGraphItemAnalytics**](MicrosoftGraphItemAnalytics.md) |  | [optional] 
**columns** | [**List[MicrosoftGraphColumnDefinition]**](MicrosoftGraphColumnDefinition.md) | The collection of column definitions reusable across lists under this site. | [optional] 
**content_types** | [**List[MicrosoftGraphContentType]**](MicrosoftGraphContentType.md) | The collection of content types defined for this site. | [optional] 
**drive** | [**MicrosoftGraphDrive**](MicrosoftGraphDrive.md) |  | [optional] 
**drives** | [**List[MicrosoftGraphDrive]**](MicrosoftGraphDrive.md) | The collection of drives (document libraries) under this site. | [optional] 
**external_columns** | [**List[MicrosoftGraphColumnDefinition]**](MicrosoftGraphColumnDefinition.md) |  | [optional] 
**items** | [**List[MicrosoftGraphBaseItem]**](MicrosoftGraphBaseItem.md) | Used to address any item contained in this site. This collection can&#39;t be enumerated. | [optional] 
**lists** | [**List[MicrosoftGraphList]**](MicrosoftGraphList.md) | The collection of lists under this site. | [optional] 
**onenote** | [**MicrosoftGraphOnenote**](MicrosoftGraphOnenote.md) |  | [optional] 
**operations** | [**List[MicrosoftGraphRichLongRunningOperation]**](MicrosoftGraphRichLongRunningOperation.md) | The collection of long-running operations on the site. | [optional] 
**pages** | [**List[MicrosoftGraphBaseSitePage]**](MicrosoftGraphBaseSitePage.md) | The collection of pages in the baseSitePages list in this site. | [optional] 
**permissions** | [**List[MicrosoftGraphPermission]**](MicrosoftGraphPermission.md) | The permissions associated with the site. Nullable. | [optional] 
**sites** | [**List[MicrosoftGraphSite]**](MicrosoftGraphSite.md) | The collection of the sub-sites under this site. | [optional] 
**term_store** | [**MicrosoftGraphTermStoreStore**](MicrosoftGraphTermStoreStore.md) |  | [optional] 
**term_stores** | [**List[MicrosoftGraphTermStoreStore]**](MicrosoftGraphTermStoreStore.md) | The collection of termStores under this site. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_site import MicrosoftGraphSite

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphSite from a JSON string
microsoft_graph_site_instance = MicrosoftGraphSite.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphSite.to_json())

# convert the object into a dict
microsoft_graph_site_dict = microsoft_graph_site_instance.to_dict()
# create an instance of MicrosoftGraphSite from a dict
microsoft_graph_site_from_dict = MicrosoftGraphSite.from_dict(microsoft_graph_site_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


