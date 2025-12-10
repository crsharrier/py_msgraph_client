# MicrosoftGraphUnifiedStorageQuota


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**deleted** | **float** |  | [optional] 
**manage_web_url** | **str** |  | [optional] 
**remaining** | **float** |  | [optional] 
**state** | **str** |  | [optional] 
**total** | **float** |  | [optional] 
**used** | **float** |  | [optional] 
**services** | [**List[MicrosoftGraphServiceStorageQuotaBreakdown]**](MicrosoftGraphServiceStorageQuotaBreakdown.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_unified_storage_quota import MicrosoftGraphUnifiedStorageQuota

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphUnifiedStorageQuota from a JSON string
microsoft_graph_unified_storage_quota_instance = MicrosoftGraphUnifiedStorageQuota.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphUnifiedStorageQuota.to_json())

# convert the object into a dict
microsoft_graph_unified_storage_quota_dict = microsoft_graph_unified_storage_quota_instance.to_dict()
# create an instance of MicrosoftGraphUnifiedStorageQuota from a dict
microsoft_graph_unified_storage_quota_from_dict = MicrosoftGraphUnifiedStorageQuota.from_dict(microsoft_graph_unified_storage_quota_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


