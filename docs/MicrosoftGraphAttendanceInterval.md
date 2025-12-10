# MicrosoftGraphAttendanceInterval


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**duration_in_seconds** | **float** | Duration of the meeting interval in seconds; that is, the difference between joinDateTime and leaveDateTime. | [optional] 
**join_date_time** | **datetime** | The time the attendee joined in UTC. | [optional] 
**leave_date_time** | **datetime** | The time the attendee left in UTC. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_attendance_interval import MicrosoftGraphAttendanceInterval

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphAttendanceInterval from a JSON string
microsoft_graph_attendance_interval_instance = MicrosoftGraphAttendanceInterval.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphAttendanceInterval.to_json())

# convert the object into a dict
microsoft_graph_attendance_interval_dict = microsoft_graph_attendance_interval_instance.to_dict()
# create an instance of MicrosoftGraphAttendanceInterval from a dict
microsoft_graph_attendance_interval_from_dict = MicrosoftGraphAttendanceInterval.from_dict(microsoft_graph_attendance_interval_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


