# MicrosoftGraphChatMessage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**attachments** | [**List[MicrosoftGraphChatMessageAttachment]**](MicrosoftGraphChatMessageAttachment.md) | References to attached objects like files, tabs, meetings etc. | [optional] 
**body** | [**MicrosoftGraphItemBody**](MicrosoftGraphItemBody.md) |  | [optional] 
**channel_identity** | [**MicrosoftGraphChannelIdentity**](MicrosoftGraphChannelIdentity.md) |  | [optional] 
**chat_id** | **str** | If the message was sent in a chat, represents the identity of the chat. | [optional] 
**created_date_time** | **datetime** | Timestamp of when the chat message was created. | [optional] 
**deleted_date_time** | **datetime** | Read only. Timestamp at which the chat message was deleted, or null if not deleted. | [optional] 
**etag** | **str** | Read-only. Version number of the chat message. | [optional] 
**event_detail** | **Dict[str, object]** |  | [optional] 
**var_from** | [**MicrosoftGraphChatMessageFromIdentitySet**](MicrosoftGraphChatMessageFromIdentitySet.md) |  | [optional] 
**importance** | [**MicrosoftGraphChatMessageImportance**](MicrosoftGraphChatMessageImportance.md) |  | [optional] 
**last_edited_date_time** | **datetime** | Read only. Timestamp when edits to the chat message were made. Triggers an &#39;Edited&#39; flag in the Teams UI. If no edits are made the value is null. | [optional] 
**last_modified_date_time** | **datetime** | Read only. Timestamp when the chat message is created (initial setting) or modified, including when a reaction is added or removed. | [optional] 
**locale** | **str** | Locale of the chat message set by the client. Always set to en-us. | [optional] 
**mentions** | [**List[MicrosoftGraphChatMessageMention]**](MicrosoftGraphChatMessageMention.md) | List of entities mentioned in the chat message. Supported entities are: user, bot, team, channel, chat, and tag. | [optional] 
**message_history** | [**List[MicrosoftGraphChatMessageHistoryItem]**](MicrosoftGraphChatMessageHistoryItem.md) | List of activity history of a message item, including modification time and actions, such as reactionAdded, reactionRemoved, or reaction changes, on the message. | [optional] 
**message_type** | [**MicrosoftGraphChatMessageType**](MicrosoftGraphChatMessageType.md) |  | [optional] 
**policy_violation** | [**MicrosoftGraphChatMessagePolicyViolation**](MicrosoftGraphChatMessagePolicyViolation.md) |  | [optional] 
**reactions** | [**List[MicrosoftGraphChatMessageReaction]**](MicrosoftGraphChatMessageReaction.md) | Reactions for this chat message (for example, Like). | [optional] 
**reply_to_id** | **str** | Read-only. ID of the parent chat message or root chat message of the thread. (Only applies to chat messages in channels, not chats.) | [optional] 
**subject** | **str** | The subject of the chat message, in plaintext. | [optional] 
**summary** | **str** | Summary text of the chat message that could be used for push notifications and summary views or fall back views. Only applies to channel chat messages, not chat messages in a chat. | [optional] 
**web_url** | **str** | Read-only. Link to the message in Microsoft Teams. | [optional] 
**hosted_contents** | [**List[MicrosoftGraphChatMessageHostedContent]**](MicrosoftGraphChatMessageHostedContent.md) | Content in a message hosted by Microsoft Teams - for example, images or code snippets. | [optional] 
**replies** | [**List[MicrosoftGraphChatMessage]**](MicrosoftGraphChatMessage.md) | Replies for a specified message. Supports $expand for channel messages. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_chat_message import MicrosoftGraphChatMessage

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphChatMessage from a JSON string
microsoft_graph_chat_message_instance = MicrosoftGraphChatMessage.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphChatMessage.to_json())

# convert the object into a dict
microsoft_graph_chat_message_dict = microsoft_graph_chat_message_instance.to_dict()
# create an instance of MicrosoftGraphChatMessage from a dict
microsoft_graph_chat_message_from_dict = MicrosoftGraphChatMessage.from_dict(microsoft_graph_chat_message_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


