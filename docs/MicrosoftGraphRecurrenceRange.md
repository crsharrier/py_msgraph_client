# MicrosoftGraphRecurrenceRange


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**end_date** | **date** | The date to stop applying the recurrence pattern. Depending on the recurrence pattern of the event, the last occurrence of the meeting may not be this date. Required if type is endDate. | [optional] 
**number_of_occurrences** | **float** | The number of times to repeat the event. Required and must be positive if type is numbered. | [optional] 
**recurrence_time_zone** | **str** | Time zone for the startDate and endDate properties. Optional. If not specified, the time zone of the event is used. | [optional] 
**start_date** | **date** | The date to start applying the recurrence pattern. The first occurrence of the meeting may be this date or later, depending on the recurrence pattern of the event. Must be the same value as the start property of the recurring event. Required. | [optional] 
**type** | [**MicrosoftGraphRecurrenceRangeType**](MicrosoftGraphRecurrenceRangeType.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_recurrence_range import MicrosoftGraphRecurrenceRange

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphRecurrenceRange from a JSON string
microsoft_graph_recurrence_range_instance = MicrosoftGraphRecurrenceRange.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphRecurrenceRange.to_json())

# convert the object into a dict
microsoft_graph_recurrence_range_dict = microsoft_graph_recurrence_range_instance.to_dict()
# create an instance of MicrosoftGraphRecurrenceRange from a dict
microsoft_graph_recurrence_range_from_dict = MicrosoftGraphRecurrenceRange.from_dict(microsoft_graph_recurrence_range_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


