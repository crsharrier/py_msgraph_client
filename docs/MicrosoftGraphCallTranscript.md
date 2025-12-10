# MicrosoftGraphCallTranscript


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**call_id** | **str** | The unique identifier for the call that is related to this transcript. Read-only. | [optional] 
**content** | **str** | The content of the transcript. Read-only. | [optional] 
**content_correlation_id** | **str** | The unique identifier that links the transcript with its corresponding recording. Read-only. | [optional] 
**created_date_time** | **datetime** | Date and time at which the transcript was created. The timestamp type represents date and time information using ISO 8601 format and is always in UTC. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z. Read-only. | [optional] 
**end_date_time** | **datetime** | Date and time at which the transcription ends. The timestamp type represents date and time information using ISO 8601 format and is always in UTC. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z. Read-only. | [optional] 
**meeting_id** | **str** | The unique identifier of the online meeting related to this transcript. Read-only. | [optional] 
**meeting_organizer** | [**MicrosoftGraphIdentitySet**](MicrosoftGraphIdentitySet.md) |  | [optional] 
**metadata_content** | **str** | The time-aligned metadata of the utterances in the transcript. Read-only. | [optional] 
**transcript_content_url** | **str** | The URL that can be used to access the content of the transcript. Read-only. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_call_transcript import MicrosoftGraphCallTranscript

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphCallTranscript from a JSON string
microsoft_graph_call_transcript_instance = MicrosoftGraphCallTranscript.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphCallTranscript.to_json())

# convert the object into a dict
microsoft_graph_call_transcript_dict = microsoft_graph_call_transcript_instance.to_dict()
# create an instance of MicrosoftGraphCallTranscript from a dict
microsoft_graph_call_transcript_from_dict = MicrosoftGraphCallTranscript.from_dict(microsoft_graph_call_transcript_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


