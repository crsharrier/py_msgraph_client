# MicrosoftGraphConversation


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**has_attachments** | **bool** | Indicates whether any of the posts within this Conversation has at least one attachment. Supports $filter (eq, ne) and $search. | [optional] 
**last_delivered_date_time** | **datetime** | The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z | [optional] 
**preview** | **str** | A short summary from the body of the latest post in this conversation. Supports $filter (eq, ne, le, ge). | [optional] 
**topic** | **str** | The topic of the conversation. This property can be set when the conversation is created, but it cannot be updated. | [optional] 
**unique_senders** | **List[str]** | All the users that sent a message to this Conversation. | [optional] 
**threads** | [**List[MicrosoftGraphConversationThread]**](MicrosoftGraphConversationThread.md) | A collection of all the conversation threads in the conversation. A navigation property. Read-only. Nullable. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_conversation import MicrosoftGraphConversation

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphConversation from a JSON string
microsoft_graph_conversation_instance = MicrosoftGraphConversation.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphConversation.to_json())

# convert the object into a dict
microsoft_graph_conversation_dict = microsoft_graph_conversation_instance.to_dict()
# create an instance of MicrosoftGraphConversation from a dict
microsoft_graph_conversation_from_dict = MicrosoftGraphConversation.from_dict(microsoft_graph_conversation_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


