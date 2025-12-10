# MicrosoftGraphTimeOffReason


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**created_by** | [**MicrosoftGraphIdentitySet**](MicrosoftGraphIdentitySet.md) |  | [optional] 
**created_date_time** | **datetime** | The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z | [optional] [readonly] 
**last_modified_by** | [**MicrosoftGraphIdentitySet**](MicrosoftGraphIdentitySet.md) |  | [optional] 
**last_modified_date_time** | **datetime** | The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z | [optional] [readonly] 
**code** | **str** | The code of the timeOffReason to represent an external identifier. This field must be unique within the team in Microsoft Teams and uses an alphanumeric format, with a maximum of 100 characters. | [optional] 
**display_name** | **str** | The name of the timeOffReason. Required. | [optional] 
**icon_type** | [**MicrosoftGraphTimeOffReasonIconType**](MicrosoftGraphTimeOffReasonIconType.md) |  | [optional] 
**is_active** | **bool** | Indicates whether the timeOffReason can be used when creating new entities or updating existing ones. Required. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_time_off_reason import MicrosoftGraphTimeOffReason

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphTimeOffReason from a JSON string
microsoft_graph_time_off_reason_instance = MicrosoftGraphTimeOffReason.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphTimeOffReason.to_json())

# convert the object into a dict
microsoft_graph_time_off_reason_dict = microsoft_graph_time_off_reason_instance.to_dict()
# create an instance of MicrosoftGraphTimeOffReason from a dict
microsoft_graph_time_off_reason_from_dict = MicrosoftGraphTimeOffReason.from_dict(microsoft_graph_time_off_reason_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


