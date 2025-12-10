# MicrosoftGraphWorkingHours


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**days_of_week** | [**List[MicrosoftGraphDayOfWeek]**](MicrosoftGraphDayOfWeek.md) | The days of the week on which the user works. | [optional] 
**end_time** | **str** | The time of the day that the user stops working. | [optional] 
**start_time** | **str** | The time of the day that the user starts working. | [optional] 
**time_zone** | [**MicrosoftGraphTimeZoneBase**](MicrosoftGraphTimeZoneBase.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_working_hours import MicrosoftGraphWorkingHours

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphWorkingHours from a JSON string
microsoft_graph_working_hours_instance = MicrosoftGraphWorkingHours.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphWorkingHours.to_json())

# convert the object into a dict
microsoft_graph_working_hours_dict = microsoft_graph_working_hours_instance.to_dict()
# create an instance of MicrosoftGraphWorkingHours from a dict
microsoft_graph_working_hours_from_dict = MicrosoftGraphWorkingHours.from_dict(microsoft_graph_working_hours_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


