# DriveListContentTypeAssociateGraphWPreHubSiteRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**hub_site_urls** | **List[str]** |  | [optional] 
**propagate_to_existing_lists** | **bool** |  | [optional] [default to False]

## Example

```python
from msgraph_client.generated.models.drive_list_content_type_associate_graph_w_pre_hub_site_request import DriveListContentTypeAssociateGraphWPreHubSiteRequest

# TODO update the JSON string below
json = "{}"
# create an instance of DriveListContentTypeAssociateGraphWPreHubSiteRequest from a JSON string
drive_list_content_type_associate_graph_w_pre_hub_site_request_instance = DriveListContentTypeAssociateGraphWPreHubSiteRequest.from_json(json)
# print the JSON string representation of the object
print(DriveListContentTypeAssociateGraphWPreHubSiteRequest.to_json())

# convert the object into a dict
drive_list_content_type_associate_graph_w_pre_hub_site_request_dict = drive_list_content_type_associate_graph_w_pre_hub_site_request_instance.to_dict()
# create an instance of DriveListContentTypeAssociateGraphWPreHubSiteRequest from a dict
drive_list_content_type_associate_graph_w_pre_hub_site_request_from_dict = DriveListContentTypeAssociateGraphWPreHubSiteRequest.from_dict(drive_list_content_type_associate_graph_w_pre_hub_site_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


