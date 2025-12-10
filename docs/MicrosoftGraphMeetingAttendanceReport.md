# MicrosoftGraphMeetingAttendanceReport


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**external_event_information** | [**List[MicrosoftGraphVirtualEventExternalInformation]**](MicrosoftGraphVirtualEventExternalInformation.md) | The external information of a virtual event. Returned only for event organizers or coorganizers. Read-only. | [optional] 
**meeting_end_date_time** | **datetime** | UTC time when the meeting ended. Read-only. | [optional] 
**meeting_start_date_time** | **datetime** | UTC time when the meeting started. Read-only. | [optional] 
**total_participant_count** | **float** | Total number of participants. Read-only. | [optional] 
**attendance_records** | [**List[MicrosoftGraphAttendanceRecord]**](MicrosoftGraphAttendanceRecord.md) | List of attendance records of an attendance report. Read-only. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_meeting_attendance_report import MicrosoftGraphMeetingAttendanceReport

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphMeetingAttendanceReport from a JSON string
microsoft_graph_meeting_attendance_report_instance = MicrosoftGraphMeetingAttendanceReport.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphMeetingAttendanceReport.to_json())

# convert the object into a dict
microsoft_graph_meeting_attendance_report_dict = microsoft_graph_meeting_attendance_report_instance.to_dict()
# create an instance of MicrosoftGraphMeetingAttendanceReport from a dict
microsoft_graph_meeting_attendance_report_from_dict = MicrosoftGraphMeetingAttendanceReport.from_dict(microsoft_graph_meeting_attendance_report_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


