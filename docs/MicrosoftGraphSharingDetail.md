# MicrosoftGraphSharingDetail


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**shared_by** | [**MicrosoftGraphInsightIdentity**](MicrosoftGraphInsightIdentity.md) |  | [optional] 
**shared_date_time** | **datetime** | The date and time the file was last shared. The timestamp represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z. Read-only. | [optional] 
**sharing_reference** | [**MicrosoftGraphResourceReference**](MicrosoftGraphResourceReference.md) |  | [optional] 
**sharing_subject** | **str** | The subject with which the document was shared. | [optional] 
**sharing_type** | **str** | Determines the way the document was shared. Can be by a 1Link1, 1Attachment1, 1Group1, 1Site1. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_sharing_detail import MicrosoftGraphSharingDetail

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphSharingDetail from a JSON string
microsoft_graph_sharing_detail_instance = MicrosoftGraphSharingDetail.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphSharingDetail.to_json())

# convert the object into a dict
microsoft_graph_sharing_detail_dict = microsoft_graph_sharing_detail_instance.to_dict()
# create an instance of MicrosoftGraphSharingDetail from a dict
microsoft_graph_sharing_detail_from_dict = MicrosoftGraphSharingDetail.from_dict(microsoft_graph_sharing_detail_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


