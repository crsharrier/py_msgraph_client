# MicrosoftGraphChatMessageMention


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **float** | Index of an entity being mentioned in the specified chatMessage. Matches the {index} value in the corresponding &lt;at id&#x3D;&#39;{index}&#39;&gt; tag in the message body. | [optional] 
**mentioned** | [**MicrosoftGraphChatMessageMentionedIdentitySet**](MicrosoftGraphChatMessageMentionedIdentitySet.md) |  | [optional] 
**mention_text** | **str** | String used to represent the mention. For example, a user&#39;s display name, a team name. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_chat_message_mention import MicrosoftGraphChatMessageMention

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphChatMessageMention from a JSON string
microsoft_graph_chat_message_mention_instance = MicrosoftGraphChatMessageMention.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphChatMessageMention.to_json())

# convert the object into a dict
microsoft_graph_chat_message_mention_dict = microsoft_graph_chat_message_mention_instance.to_dict()
# create an instance of MicrosoftGraphChatMessageMention from a dict
microsoft_graph_chat_message_mention_from_dict = MicrosoftGraphChatMessageMention.from_dict(microsoft_graph_chat_message_mention_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


