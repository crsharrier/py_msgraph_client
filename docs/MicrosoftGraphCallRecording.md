# MicrosoftGraphCallRecording


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**call_id** | **str** | The unique identifier for the call that is related to this recording. Read-only. | [optional] 
**content** | **str** | The content of the recording. Read-only. | [optional] 
**content_correlation_id** | **str** | The unique identifier that links the transcript with its corresponding recording. Read-only. | [optional] 
**created_date_time** | **datetime** | Date and time at which the recording was created. The timestamp type represents date and time information using ISO 8601 format and is always in UTC. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z. Read-only. | [optional] 
**end_date_time** | **datetime** | Date and time at which the recording ends. The timestamp type represents date and time information using ISO 8601 format and is always in UTC. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z. Read-only. | [optional] 
**meeting_id** | **str** | The unique identifier of the onlineMeeting related to this recording. Read-only. | [optional] 
**meeting_organizer** | [**MicrosoftGraphIdentitySet**](MicrosoftGraphIdentitySet.md) |  | [optional] 
**recording_content_url** | **str** | The URL that can be used to access the content of the recording. Read-only. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_call_recording import MicrosoftGraphCallRecording

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphCallRecording from a JSON string
microsoft_graph_call_recording_instance = MicrosoftGraphCallRecording.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphCallRecording.to_json())

# convert the object into a dict
microsoft_graph_call_recording_dict = microsoft_graph_call_recording_instance.to_dict()
# create an instance of MicrosoftGraphCallRecording from a dict
microsoft_graph_call_recording_from_dict = MicrosoftGraphCallRecording.from_dict(microsoft_graph_call_recording_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


