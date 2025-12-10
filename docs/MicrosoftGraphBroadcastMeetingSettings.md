# MicrosoftGraphBroadcastMeetingSettings


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**allowed_audience** | [**MicrosoftGraphBroadcastMeetingAudience**](MicrosoftGraphBroadcastMeetingAudience.md) |  | [optional] 
**captions** | [**MicrosoftGraphBroadcastMeetingCaptionSettings**](MicrosoftGraphBroadcastMeetingCaptionSettings.md) |  | [optional] 
**is_attendee_report_enabled** | **bool** | Indicates whether attendee report is enabled for this Teams live event. Default value is false. | [optional] 
**is_question_and_answer_enabled** | **bool** | Indicates whether Q&amp;A is enabled for this Teams live event. Default value is false. | [optional] 
**is_recording_enabled** | **bool** | Indicates whether recording is enabled for this Teams live event. Default value is false. | [optional] 
**is_video_on_demand_enabled** | **bool** | Indicates whether video on demand is enabled for this Teams live event. Default value is false. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_broadcast_meeting_settings import MicrosoftGraphBroadcastMeetingSettings

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphBroadcastMeetingSettings from a JSON string
microsoft_graph_broadcast_meeting_settings_instance = MicrosoftGraphBroadcastMeetingSettings.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphBroadcastMeetingSettings.to_json())

# convert the object into a dict
microsoft_graph_broadcast_meeting_settings_dict = microsoft_graph_broadcast_meeting_settings_instance.to_dict()
# create an instance of MicrosoftGraphBroadcastMeetingSettings from a dict
microsoft_graph_broadcast_meeting_settings_from_dict = MicrosoftGraphBroadcastMeetingSettings.from_dict(microsoft_graph_broadcast_meeting_settings_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


