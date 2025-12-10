# MicrosoftGraphJoinMeetingIdSettings


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**is_passcode_required** | **bool** | Indicates whether a passcode is required to join a meeting when using joinMeetingId. Optional. | [optional] 
**join_meeting_id** | **str** | The meeting ID to be used to join a meeting. Optional. Read-only. | [optional] 
**passcode** | **str** | The passcode to join a meeting.  Optional. Read-only. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_join_meeting_id_settings import MicrosoftGraphJoinMeetingIdSettings

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphJoinMeetingIdSettings from a JSON string
microsoft_graph_join_meeting_id_settings_instance = MicrosoftGraphJoinMeetingIdSettings.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphJoinMeetingIdSettings.to_json())

# convert the object into a dict
microsoft_graph_join_meeting_id_settings_dict = microsoft_graph_join_meeting_id_settings_instance.to_dict()
# create an instance of MicrosoftGraphJoinMeetingIdSettings from a dict
microsoft_graph_join_meeting_id_settings_from_dict = MicrosoftGraphJoinMeetingIdSettings.from_dict(microsoft_graph_join_meeting_id_settings_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


