# MicrosoftGraphChannel


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**created_date_time** | **datetime** | Read only. Timestamp at which the channel was created. | [optional] 
**description** | **str** | Optional textual description for the channel. | [optional] 
**display_name** | **str** | Channel name as it will appear to the user in Microsoft Teams. The maximum length is 50 characters. | [optional] 
**email** | **str** | The email address for sending messages to the channel. Read-only. | [optional] 
**is_archived** | **bool** | Indicates whether the channel is archived. Read-only. | [optional] 
**is_favorite_by_default** | **bool** | Indicates whether the channel should be marked as recommended for all members of the team to show in their channel list. Note: All recommended channels automatically show in the channels list for education and frontline worker users. The property can only be set programmatically via the Create team method. The default value is false. | [optional] 
**membership_type** | [**MicrosoftGraphChannelMembershipType**](MicrosoftGraphChannelMembershipType.md) |  | [optional] 
**summary** | [**MicrosoftGraphChannelSummary**](MicrosoftGraphChannelSummary.md) |  | [optional] 
**tenant_id** | **str** | The ID of the Microsoft Entra tenant. | [optional] 
**web_url** | **str** | A hyperlink that will go to the channel in Microsoft Teams. This is the URL that you get when you right-click a channel in Microsoft Teams and select Get link to channel. This URL should be treated as an opaque blob, and not parsed. Read-only. | [optional] 
**all_members** | [**List[MicrosoftGraphConversationMember]**](MicrosoftGraphConversationMember.md) | A collection of membership records associated with the channel, including both direct and indirect members of shared channels. | [optional] 
**files_folder** | [**MicrosoftGraphDriveItem**](MicrosoftGraphDriveItem.md) |  | [optional] 
**members** | [**List[MicrosoftGraphConversationMember]**](MicrosoftGraphConversationMember.md) | A collection of membership records associated with the channel. | [optional] 
**messages** | [**List[MicrosoftGraphChatMessage]**](MicrosoftGraphChatMessage.md) | A collection of all the messages in the channel. A navigation property. Nullable. | [optional] 
**shared_with_teams** | [**List[MicrosoftGraphSharedWithChannelTeamInfo]**](MicrosoftGraphSharedWithChannelTeamInfo.md) | A collection of teams with which a channel is shared. | [optional] 
**tabs** | [**List[MicrosoftGraphTeamsTab]**](MicrosoftGraphTeamsTab.md) | A collection of all the tabs in the channel. A navigation property. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_channel import MicrosoftGraphChannel

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphChannel from a JSON string
microsoft_graph_channel_instance = MicrosoftGraphChannel.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphChannel.to_json())

# convert the object into a dict
microsoft_graph_channel_dict = microsoft_graph_channel_instance.to_dict()
# create an instance of MicrosoftGraphChannel from a dict
microsoft_graph_channel_from_dict = MicrosoftGraphChannel.from_dict(microsoft_graph_channel_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


