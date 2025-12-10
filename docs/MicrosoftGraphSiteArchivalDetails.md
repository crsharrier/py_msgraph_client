# MicrosoftGraphSiteArchivalDetails


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**archive_status** | [**MicrosoftGraphSiteArchiveStatus**](MicrosoftGraphSiteArchiveStatus.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_site_archival_details import MicrosoftGraphSiteArchivalDetails

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphSiteArchivalDetails from a JSON string
microsoft_graph_site_archival_details_instance = MicrosoftGraphSiteArchivalDetails.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphSiteArchivalDetails.to_json())

# convert the object into a dict
microsoft_graph_site_archival_details_dict = microsoft_graph_site_archival_details_instance.to_dict()
# create an instance of MicrosoftGraphSiteArchivalDetails from a dict
microsoft_graph_site_archival_details_from_dict = MicrosoftGraphSiteArchivalDetails.from_dict(microsoft_graph_site_archival_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


