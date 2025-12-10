# MicrosoftGraphQuota


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**deleted** | **float** | Total space consumed by files in the recycle bin, in bytes. Read-only. | [optional] 
**remaining** | **float** | Total space remaining before reaching the capacity limit, in bytes. Read-only. | [optional] 
**state** | **str** | Enumeration value that indicates the state of the storage space. Read-only. | [optional] 
**storage_plan_information** | [**MicrosoftGraphStoragePlanInformation**](MicrosoftGraphStoragePlanInformation.md) |  | [optional] 
**total** | **float** | Total allowed storage space, in bytes. Read-only. | [optional] 
**used** | **float** | Total space used, in bytes. Read-only. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_quota import MicrosoftGraphQuota

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphQuota from a JSON string
microsoft_graph_quota_instance = MicrosoftGraphQuota.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphQuota.to_json())

# convert the object into a dict
microsoft_graph_quota_dict = microsoft_graph_quota_instance.to_dict()
# create an instance of MicrosoftGraphQuota from a dict
microsoft_graph_quota_from_dict = MicrosoftGraphQuota.from_dict(microsoft_graph_quota_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


