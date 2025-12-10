# MicrosoftGraphMeetingParticipants


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**attendees** | [**List[MicrosoftGraphMeetingParticipantInfo]**](MicrosoftGraphMeetingParticipantInfo.md) | Information about the meeting attendees. | [optional] 
**organizer** | [**MicrosoftGraphMeetingParticipantInfo**](MicrosoftGraphMeetingParticipantInfo.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_meeting_participants import MicrosoftGraphMeetingParticipants

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphMeetingParticipants from a JSON string
microsoft_graph_meeting_participants_instance = MicrosoftGraphMeetingParticipants.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphMeetingParticipants.to_json())

# convert the object into a dict
microsoft_graph_meeting_participants_dict = microsoft_graph_meeting_participants_instance.to_dict()
# create an instance of MicrosoftGraphMeetingParticipants from a dict
microsoft_graph_meeting_participants_from_dict = MicrosoftGraphMeetingParticipants.from_dict(microsoft_graph_meeting_participants_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


