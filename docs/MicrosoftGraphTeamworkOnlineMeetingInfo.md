# MicrosoftGraphTeamworkOnlineMeetingInfo


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**calendar_event_id** | **str** | The identifier of the calendar event associated with the meeting. | [optional] 
**join_web_url** | **str** | The URL that users click to join or uniquely identify the meeting. | [optional] 
**organizer** | [**MicrosoftGraphTeamworkUserIdentity**](MicrosoftGraphTeamworkUserIdentity.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_teamwork_online_meeting_info import MicrosoftGraphTeamworkOnlineMeetingInfo

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphTeamworkOnlineMeetingInfo from a JSON string
microsoft_graph_teamwork_online_meeting_info_instance = MicrosoftGraphTeamworkOnlineMeetingInfo.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphTeamworkOnlineMeetingInfo.to_json())

# convert the object into a dict
microsoft_graph_teamwork_online_meeting_info_dict = microsoft_graph_teamwork_online_meeting_info_instance.to_dict()
# create an instance of MicrosoftGraphTeamworkOnlineMeetingInfo from a dict
microsoft_graph_teamwork_online_meeting_info_from_dict = MicrosoftGraphTeamworkOnlineMeetingInfo.from_dict(microsoft_graph_teamwork_online_meeting_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


