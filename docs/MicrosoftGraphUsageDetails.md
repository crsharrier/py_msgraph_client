# MicrosoftGraphUsageDetails


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**last_accessed_date_time** | **datetime** | The date and time the resource was last accessed by the user. The timestamp represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z. Read-only. | [optional] 
**last_modified_date_time** | **datetime** | The date and time the resource was last modified by the user. The timestamp represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z. Read-only. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_usage_details import MicrosoftGraphUsageDetails

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphUsageDetails from a JSON string
microsoft_graph_usage_details_instance = MicrosoftGraphUsageDetails.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphUsageDetails.to_json())

# convert the object into a dict
microsoft_graph_usage_details_dict = microsoft_graph_usage_details_instance.to_dict()
# create an instance of MicrosoftGraphUsageDetails from a dict
microsoft_graph_usage_details_from_dict = MicrosoftGraphUsageDetails.from_dict(microsoft_graph_usage_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


