# MicrosoftGraphWorkingTimeSchedule


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_working_time_schedule import MicrosoftGraphWorkingTimeSchedule

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphWorkingTimeSchedule from a JSON string
microsoft_graph_working_time_schedule_instance = MicrosoftGraphWorkingTimeSchedule.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphWorkingTimeSchedule.to_json())

# convert the object into a dict
microsoft_graph_working_time_schedule_dict = microsoft_graph_working_time_schedule_instance.to_dict()
# create an instance of MicrosoftGraphWorkingTimeSchedule from a dict
microsoft_graph_working_time_schedule_from_dict = MicrosoftGraphWorkingTimeSchedule.from_dict(microsoft_graph_working_time_schedule_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


