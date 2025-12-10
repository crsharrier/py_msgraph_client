# MicrosoftGraphRecurrencePattern


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**day_of_month** | **float** | The day of the month on which the event occurs. Required if type is absoluteMonthly or absoluteYearly. | [optional] 
**days_of_week** | [**List[MicrosoftGraphDayOfWeek]**](MicrosoftGraphDayOfWeek.md) | A collection of the days of the week on which the event occurs. The possible values are: sunday, monday, tuesday, wednesday, thursday, friday, saturday. If type is relativeMonthly or relativeYearly, and daysOfWeek specifies more than one day, the event falls on the first day that satisfies the pattern.  Required if type is weekly, relativeMonthly, or relativeYearly. | [optional] 
**first_day_of_week** | [**MicrosoftGraphDayOfWeek**](MicrosoftGraphDayOfWeek.md) |  | [optional] 
**index** | [**MicrosoftGraphWeekIndex**](MicrosoftGraphWeekIndex.md) |  | [optional] 
**interval** | **float** | The number of units between occurrences, where units can be in days, weeks, months, or years, depending on the type. Required. | [optional] 
**month** | **float** | The month in which the event occurs.  This is a number from 1 to 12. | [optional] 
**type** | [**MicrosoftGraphRecurrencePatternType**](MicrosoftGraphRecurrencePatternType.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_recurrence_pattern import MicrosoftGraphRecurrencePattern

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphRecurrencePattern from a JSON string
microsoft_graph_recurrence_pattern_instance = MicrosoftGraphRecurrencePattern.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphRecurrencePattern.to_json())

# convert the object into a dict
microsoft_graph_recurrence_pattern_dict = microsoft_graph_recurrence_pattern_instance.to_dict()
# create an instance of MicrosoftGraphRecurrencePattern from a dict
microsoft_graph_recurrence_pattern_from_dict = MicrosoftGraphRecurrencePattern.from_dict(microsoft_graph_recurrence_pattern_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


