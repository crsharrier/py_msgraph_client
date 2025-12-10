# MicrosoftGraphChatMessageReaction


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**created_date_time** | **datetime** | The timestamp type represents date and time information using ISO 8601 format and is always in UTC. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z. | [optional] 
**display_name** | **str** | The name of the reaction. | [optional] 
**reaction_content_url** | **str** | The hosted content URL for the custom reaction type. | [optional] 
**reaction_type** | **str** | The reaction type. Supported values include Unicode characters, custom, and some backward-compatible reaction types, such as like, angry, sad, laugh, heart, and surprised. | [optional] 
**user** | [**MicrosoftGraphChatMessageReactionIdentitySet**](MicrosoftGraphChatMessageReactionIdentitySet.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_chat_message_reaction import MicrosoftGraphChatMessageReaction

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphChatMessageReaction from a JSON string
microsoft_graph_chat_message_reaction_instance = MicrosoftGraphChatMessageReaction.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphChatMessageReaction.to_json())

# convert the object into a dict
microsoft_graph_chat_message_reaction_dict = microsoft_graph_chat_message_reaction_instance.to_dict()
# create an instance of MicrosoftGraphChatMessageReaction from a dict
microsoft_graph_chat_message_reaction_from_dict = MicrosoftGraphChatMessageReaction.from_dict(microsoft_graph_chat_message_reaction_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


