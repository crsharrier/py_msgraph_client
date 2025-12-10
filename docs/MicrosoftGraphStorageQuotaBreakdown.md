# MicrosoftGraphStorageQuotaBreakdown


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**display_name** | **str** |  | [optional] 
**manage_web_url** | **str** |  | [optional] 
**used** | **float** |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_storage_quota_breakdown import MicrosoftGraphStorageQuotaBreakdown

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphStorageQuotaBreakdown from a JSON string
microsoft_graph_storage_quota_breakdown_instance = MicrosoftGraphStorageQuotaBreakdown.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphStorageQuotaBreakdown.to_json())

# convert the object into a dict
microsoft_graph_storage_quota_breakdown_dict = microsoft_graph_storage_quota_breakdown_instance.to_dict()
# create an instance of MicrosoftGraphStorageQuotaBreakdown from a dict
microsoft_graph_storage_quota_breakdown_from_dict = MicrosoftGraphStorageQuotaBreakdown.from_dict(microsoft_graph_storage_quota_breakdown_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


