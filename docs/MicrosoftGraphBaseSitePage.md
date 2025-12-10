# MicrosoftGraphBaseSitePage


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
**page_layout** | [**MicrosoftGraphPageLayoutType**](MicrosoftGraphPageLayoutType.md) |  | [optional] 
**publishing_state** | [**MicrosoftGraphPublicationFacet**](MicrosoftGraphPublicationFacet.md) |  | [optional] 
**title** | **str** | Title of the sitePage. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_base_site_page import MicrosoftGraphBaseSitePage

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphBaseSitePage from a JSON string
microsoft_graph_base_site_page_instance = MicrosoftGraphBaseSitePage.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphBaseSitePage.to_json())

# convert the object into a dict
microsoft_graph_base_site_page_dict = microsoft_graph_base_site_page_instance.to_dict()
# create an instance of MicrosoftGraphBaseSitePage from a dict
microsoft_graph_base_site_page_from_dict = MicrosoftGraphBaseSitePage.from_dict(microsoft_graph_base_site_page_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


