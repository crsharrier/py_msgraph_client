# MicrosoftGraphChatMessageMentionedIdentitySet


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**application** | [**MicrosoftGraphIdentity**](MicrosoftGraphIdentity.md) |  | [optional] 
**device** | [**MicrosoftGraphIdentity**](MicrosoftGraphIdentity.md) |  | [optional] 
**user** | [**MicrosoftGraphIdentity**](MicrosoftGraphIdentity.md) |  | [optional] 
**conversation** | [**MicrosoftGraphTeamworkConversationIdentity**](MicrosoftGraphTeamworkConversationIdentity.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_chat_message_mentioned_identity_set import MicrosoftGraphChatMessageMentionedIdentitySet

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphChatMessageMentionedIdentitySet from a JSON string
microsoft_graph_chat_message_mentioned_identity_set_instance = MicrosoftGraphChatMessageMentionedIdentitySet.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphChatMessageMentionedIdentitySet.to_json())

# convert the object into a dict
microsoft_graph_chat_message_mentioned_identity_set_dict = microsoft_graph_chat_message_mentioned_identity_set_instance.to_dict()
# create an instance of MicrosoftGraphChatMessageMentionedIdentitySet from a dict
microsoft_graph_chat_message_mentioned_identity_set_from_dict = MicrosoftGraphChatMessageMentionedIdentitySet.from_dict(microsoft_graph_chat_message_mentioned_identity_set_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


