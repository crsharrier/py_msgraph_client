# MicrosoftGraphAttendanceRecord


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**attendance_intervals** | [**List[MicrosoftGraphAttendanceInterval]**](MicrosoftGraphAttendanceInterval.md) | List of time periods between joining and leaving a meeting. | [optional] 
**email_address** | **str** | Email address of the user associated with this attendance record. | [optional] 
**external_registration_information** | [**MicrosoftGraphVirtualEventExternalRegistrationInformation**](MicrosoftGraphVirtualEventExternalRegistrationInformation.md) |  | [optional] 
**identity** | [**MicrosoftGraphIdentity**](MicrosoftGraphIdentity.md) |  | [optional] 
**registration_id** | **str** | Unique identifier of a virtualEventRegistration that is available to all participants registered for the virtualEventWebinar. | [optional] 
**role** | **str** | Role of the attendee. Possible values are: None, Attendee, Presenter, and Organizer. | [optional] 
**total_attendance_in_seconds** | **float** | Total duration of the attendances in seconds. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_attendance_record import MicrosoftGraphAttendanceRecord

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphAttendanceRecord from a JSON string
microsoft_graph_attendance_record_instance = MicrosoftGraphAttendanceRecord.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphAttendanceRecord.to_json())

# convert the object into a dict
microsoft_graph_attendance_record_dict = microsoft_graph_attendance_record_instance.to_dict()
# create an instance of MicrosoftGraphAttendanceRecord from a dict
microsoft_graph_attendance_record_from_dict = MicrosoftGraphAttendanceRecord.from_dict(microsoft_graph_attendance_record_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


