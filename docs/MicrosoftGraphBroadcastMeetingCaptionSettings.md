# MicrosoftGraphBroadcastMeetingCaptionSettings


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**is_caption_enabled** | **bool** | Indicates whether captions are enabled for this Teams live event. | [optional] 
**spoken_language** | **str** | The spoken language. | [optional] 
**translation_languages** | **List[Optional[str]]** | The translation languages (choose up to 6). | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_broadcast_meeting_caption_settings import MicrosoftGraphBroadcastMeetingCaptionSettings

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphBroadcastMeetingCaptionSettings from a JSON string
microsoft_graph_broadcast_meeting_caption_settings_instance = MicrosoftGraphBroadcastMeetingCaptionSettings.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphBroadcastMeetingCaptionSettings.to_json())

# convert the object into a dict
microsoft_graph_broadcast_meeting_caption_settings_dict = microsoft_graph_broadcast_meeting_caption_settings_instance.to_dict()
# create an instance of MicrosoftGraphBroadcastMeetingCaptionSettings from a dict
microsoft_graph_broadcast_meeting_caption_settings_from_dict = MicrosoftGraphBroadcastMeetingCaptionSettings.from_dict(microsoft_graph_broadcast_meeting_caption_settings_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


