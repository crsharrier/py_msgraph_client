# MicrosoftGraphShiftActivity


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** | Customer defined code for the shiftActivity. Required. | [optional] 
**display_name** | **str** | The name of the shiftActivity. Required. | [optional] 
**end_date_time** | **datetime** | The end date and time for the shiftActivity. The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z. Required. | [optional] 
**is_paid** | **bool** | Indicates whether the microsoft.graph.user should be paid for the activity during their shift. Required. | [optional] 
**start_date_time** | **datetime** | The start date and time for the shiftActivity. The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z. Required. | [optional] 
**theme** | [**MicrosoftGraphScheduleEntityTheme**](MicrosoftGraphScheduleEntityTheme.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_shift_activity import MicrosoftGraphShiftActivity

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphShiftActivity from a JSON string
microsoft_graph_shift_activity_instance = MicrosoftGraphShiftActivity.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphShiftActivity.to_json())

# convert the object into a dict
microsoft_graph_shift_activity_dict = microsoft_graph_shift_activity_instance.to_dict()
# create an instance of MicrosoftGraphShiftActivity from a dict
microsoft_graph_shift_activity_from_dict = MicrosoftGraphShiftActivity.from_dict(microsoft_graph_shift_activity_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


