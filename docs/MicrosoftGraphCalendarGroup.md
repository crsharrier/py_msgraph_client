# MicrosoftGraphCalendarGroup


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**change_key** | **str** | Identifies the version of the calendar group. Every time the calendar group is changed, ChangeKey changes as well. This allows Exchange to apply changes to the correct version of the object. Read-only. | [optional] 
**class_id** | **str** | The class identifier. Read-only. | [optional] 
**name** | **str** | The group name. | [optional] 
**calendars** | [**List[MicrosoftGraphCalendar]**](MicrosoftGraphCalendar.md) | The calendars in the calendar group. Navigation property. Read-only. Nullable. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_calendar_group import MicrosoftGraphCalendarGroup

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphCalendarGroup from a JSON string
microsoft_graph_calendar_group_instance = MicrosoftGraphCalendarGroup.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphCalendarGroup.to_json())

# convert the object into a dict
microsoft_graph_calendar_group_dict = microsoft_graph_calendar_group_instance.to_dict()
# create an instance of MicrosoftGraphCalendarGroup from a dict
microsoft_graph_calendar_group_from_dict = MicrosoftGraphCalendarGroup.from_dict(microsoft_graph_calendar_group_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


