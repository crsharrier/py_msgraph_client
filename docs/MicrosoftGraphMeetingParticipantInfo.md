# MicrosoftGraphMeetingParticipantInfo


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**identity** | [**MicrosoftGraphIdentitySet**](MicrosoftGraphIdentitySet.md) |  | [optional] 
**role** | [**MicrosoftGraphOnlineMeetingRole**](MicrosoftGraphOnlineMeetingRole.md) |  | [optional] 
**upn** | **str** | User principal name of the participant. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_meeting_participant_info import MicrosoftGraphMeetingParticipantInfo

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphMeetingParticipantInfo from a JSON string
microsoft_graph_meeting_participant_info_instance = MicrosoftGraphMeetingParticipantInfo.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphMeetingParticipantInfo.to_json())

# convert the object into a dict
microsoft_graph_meeting_participant_info_dict = microsoft_graph_meeting_participant_info_instance.to_dict()
# create an instance of MicrosoftGraphMeetingParticipantInfo from a dict
microsoft_graph_meeting_participant_info_from_dict = MicrosoftGraphMeetingParticipantInfo.from_dict(microsoft_graph_meeting_participant_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


