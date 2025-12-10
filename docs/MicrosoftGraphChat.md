# MicrosoftGraphChat


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**chat_type** | [**MicrosoftGraphChatType**](MicrosoftGraphChatType.md) |  | [optional] 
**created_date_time** | **datetime** | Date and time at which the chat was created. Read-only. | [optional] 
**is_hidden_for_all_members** | **bool** | Indicates whether the chat is hidden for all its members. Read-only. | [optional] 
**last_updated_date_time** | **datetime** | Date and time at which the chat was renamed or the list of members was last changed. Read-only. | [optional] 
**online_meeting_info** | [**MicrosoftGraphTeamworkOnlineMeetingInfo**](MicrosoftGraphTeamworkOnlineMeetingInfo.md) |  | [optional] 
**tenant_id** | **str** | The identifier of the tenant in which the chat was created. Read-only. | [optional] 
**topic** | **str** | (Optional) Subject or topic for the chat. Only available for group chats. | [optional] 
**viewpoint** | [**MicrosoftGraphChatViewpoint**](MicrosoftGraphChatViewpoint.md) |  | [optional] 
**web_url** | **str** | The URL for the chat in Microsoft Teams. The URL should be treated as an opaque blob, and not parsed. Read-only. | [optional] 
**installed_apps** | [**List[MicrosoftGraphTeamsAppInstallation]**](MicrosoftGraphTeamsAppInstallation.md) | A collection of all the apps in the chat. Nullable. | [optional] 
**last_message_preview** | [**MicrosoftGraphChatMessageInfo**](MicrosoftGraphChatMessageInfo.md) |  | [optional] 
**members** | [**List[MicrosoftGraphConversationMember]**](MicrosoftGraphConversationMember.md) | A collection of all the members in the chat. Nullable. | [optional] 
**messages** | [**List[MicrosoftGraphChatMessage]**](MicrosoftGraphChatMessage.md) | A collection of all the messages in the chat. Nullable. | [optional] 
**permission_grants** | [**List[MicrosoftGraphResourceSpecificPermissionGrant]**](MicrosoftGraphResourceSpecificPermissionGrant.md) | A collection of permissions granted to apps for the chat. | [optional] 
**pinned_messages** | [**List[MicrosoftGraphPinnedChatMessageInfo]**](MicrosoftGraphPinnedChatMessageInfo.md) | A collection of all the pinned messages in the chat. Nullable. | [optional] 
**tabs** | [**List[MicrosoftGraphTeamsTab]**](MicrosoftGraphTeamsTab.md) | A collection of all the tabs in the chat. Nullable. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_chat import MicrosoftGraphChat

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphChat from a JSON string
microsoft_graph_chat_instance = MicrosoftGraphChat.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphChat.to_json())

# convert the object into a dict
microsoft_graph_chat_dict = microsoft_graph_chat_instance.to_dict()
# create an instance of MicrosoftGraphChat from a dict
microsoft_graph_chat_from_dict = MicrosoftGraphChat.from_dict(microsoft_graph_chat_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


