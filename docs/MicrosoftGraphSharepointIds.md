# MicrosoftGraphSharepointIds


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**list_id** | **str** | The unique identifier (guid) for the item&#39;s list in SharePoint. | [optional] 
**list_item_id** | **str** | An integer identifier for the item within the containing list. | [optional] 
**list_item_unique_id** | **str** | The unique identifier (guid) for the item within OneDrive for Business or a SharePoint site. | [optional] 
**site_id** | **str** | The unique identifier (guid) for the item&#39;s site collection (SPSite). | [optional] 
**site_url** | **str** | The SharePoint URL for the site that contains the item. | [optional] 
**tenant_id** | **str** | The unique identifier (guid) for the tenancy. | [optional] 
**web_id** | **str** | The unique identifier (guid) for the item&#39;s site (SPWeb). | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_sharepoint_ids import MicrosoftGraphSharepointIds

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphSharepointIds from a JSON string
microsoft_graph_sharepoint_ids_instance = MicrosoftGraphSharepointIds.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphSharepointIds.to_json())

# convert the object into a dict
microsoft_graph_sharepoint_ids_dict = microsoft_graph_sharepoint_ids_instance.to_dict()
# create an instance of MicrosoftGraphSharepointIds from a dict
microsoft_graph_sharepoint_ids_from_dict = MicrosoftGraphSharepointIds.from_dict(microsoft_graph_sharepoint_ids_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


