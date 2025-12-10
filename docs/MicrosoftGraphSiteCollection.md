# MicrosoftGraphSiteCollection


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**archival_details** | [**MicrosoftGraphSiteArchivalDetails**](MicrosoftGraphSiteArchivalDetails.md) |  | [optional] 
**data_location_code** | **str** | The geographic region code for where this site collection resides. Only present for multi-geo tenants. Read-only. | [optional] 
**hostname** | **str** | The hostname for the site collection. Read-only. | [optional] 
**root** | **Dict[str, object]** |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_site_collection import MicrosoftGraphSiteCollection

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphSiteCollection from a JSON string
microsoft_graph_site_collection_instance = MicrosoftGraphSiteCollection.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphSiteCollection.to_json())

# convert the object into a dict
microsoft_graph_site_collection_dict = microsoft_graph_site_collection_instance.to_dict()
# create an instance of MicrosoftGraphSiteCollection from a dict
microsoft_graph_site_collection_from_dict = MicrosoftGraphSiteCollection.from_dict(microsoft_graph_site_collection_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


