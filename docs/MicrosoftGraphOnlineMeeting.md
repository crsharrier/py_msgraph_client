# MicrosoftGraphOnlineMeeting


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**allow_attendee_to_enable_camera** | **bool** | Indicates whether attendees can turn on their camera. | [optional] 
**allow_attendee_to_enable_mic** | **bool** | Indicates whether attendees can turn on their microphone. | [optional] 
**allow_breakout_rooms** | **bool** | Indicates whether breakout rooms are enabled for the meeting. | [optional] 
**allow_copying_and_sharing_meeting_content** | **bool** | Indicates whether the ability to copy and share meeting content is enabled for the meeting. | [optional] 
**allowed_lobby_admitters** | [**MicrosoftGraphAllowedLobbyAdmitterRoles**](MicrosoftGraphAllowedLobbyAdmitterRoles.md) |  | [optional] 
**allowed_presenters** | [**MicrosoftGraphOnlineMeetingPresenters**](MicrosoftGraphOnlineMeetingPresenters.md) |  | [optional] 
**allow_live_share** | [**MicrosoftGraphMeetingLiveShareOptions**](MicrosoftGraphMeetingLiveShareOptions.md) |  | [optional] 
**allow_meeting_chat** | [**MicrosoftGraphMeetingChatMode**](MicrosoftGraphMeetingChatMode.md) |  | [optional] 
**allow_participants_to_change_name** | **bool** | Specifies if participants are allowed to rename themselves in an instance of the meeting. | [optional] 
**allow_power_point_sharing** | **bool** | Indicates whether PowerPoint live is enabled for the meeting. | [optional] 
**allow_recording** | **bool** | Indicates whether recording is enabled for the meeting. | [optional] 
**allow_teamwork_reactions** | **bool** | Indicates if Teams reactions are enabled for the meeting. | [optional] 
**allow_transcription** | **bool** | Indicates whether transcription is enabled for the meeting. | [optional] 
**allow_whiteboard** | **bool** | Indicates whether whiteboard is enabled for the meeting. | [optional] 
**audio_conferencing** | [**MicrosoftGraphAudioConferencing**](MicrosoftGraphAudioConferencing.md) |  | [optional] 
**chat_info** | [**MicrosoftGraphChatInfo**](MicrosoftGraphChatInfo.md) |  | [optional] 
**chat_restrictions** | [**MicrosoftGraphChatRestrictions**](MicrosoftGraphChatRestrictions.md) |  | [optional] 
**is_end_to_end_encryption_enabled** | **bool** | Indicates whether end-to-end encryption (E2EE) is enabled for the online meeting. | [optional] 
**is_entry_exit_announced** | **bool** | Indicates whether to announce when callers join or leave. | [optional] 
**join_information** | [**MicrosoftGraphItemBody**](MicrosoftGraphItemBody.md) |  | [optional] 
**join_meeting_id_settings** | [**MicrosoftGraphJoinMeetingIdSettings**](MicrosoftGraphJoinMeetingIdSettings.md) |  | [optional] 
**join_web_url** | **str** | The join URL of the online meeting. Read-only. | [optional] 
**lobby_bypass_settings** | [**MicrosoftGraphLobbyBypassSettings**](MicrosoftGraphLobbyBypassSettings.md) |  | [optional] 
**record_automatically** | **bool** | Indicates whether to record the meeting automatically. | [optional] 
**share_meeting_chat_history_default** | [**MicrosoftGraphMeetingChatHistoryDefaultMode**](MicrosoftGraphMeetingChatHistoryDefaultMode.md) |  | [optional] 
**subject** | **str** | The subject of the online meeting. | [optional] 
**video_teleconference_id** | **str** | The video teleconferencing ID. Read-only. | [optional] 
**watermark_protection** | [**MicrosoftGraphWatermarkProtectionValues**](MicrosoftGraphWatermarkProtectionValues.md) |  | [optional] 
**attendance_reports** | [**List[MicrosoftGraphMeetingAttendanceReport]**](MicrosoftGraphMeetingAttendanceReport.md) | The attendance reports of an online meeting. Read-only. | [optional] 
**attendee_report** | **str** | The content stream of the attendee report of a Microsoft Teams live event. Read-only. | [optional] 
**broadcast_settings** | [**MicrosoftGraphBroadcastMeetingSettings**](MicrosoftGraphBroadcastMeetingSettings.md) |  | [optional] 
**creation_date_time** | **datetime** | The meeting creation time in UTC. Read-only. | [optional] 
**end_date_time** | **datetime** | The meeting end time in UTC. Required when you create an online meeting. | [optional] 
**external_id** | **str** | The external ID that is a custom identifier. Optional. | [optional] 
**is_broadcast** | **bool** | Indicates whether this meeting is a Teams live event. | [optional] 
**meeting_template_id** | **str** | The ID of the meeting template. | [optional] 
**participants** | [**MicrosoftGraphMeetingParticipants**](MicrosoftGraphMeetingParticipants.md) |  | [optional] 
**start_date_time** | **datetime** | The meeting start time in UTC. | [optional] 
**recordings** | [**List[MicrosoftGraphCallRecording]**](MicrosoftGraphCallRecording.md) | The recordings of an online meeting. Read-only. | [optional] 
**transcripts** | [**List[MicrosoftGraphCallTranscript]**](MicrosoftGraphCallTranscript.md) | The transcripts of an online meeting. Read-only. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_online_meeting import MicrosoftGraphOnlineMeeting

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphOnlineMeeting from a JSON string
microsoft_graph_online_meeting_instance = MicrosoftGraphOnlineMeeting.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphOnlineMeeting.to_json())

# convert the object into a dict
microsoft_graph_online_meeting_dict = microsoft_graph_online_meeting_instance.to_dict()
# create an instance of MicrosoftGraphOnlineMeeting from a dict
microsoft_graph_online_meeting_from_dict = MicrosoftGraphOnlineMeeting.from_dict(microsoft_graph_online_meeting_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


