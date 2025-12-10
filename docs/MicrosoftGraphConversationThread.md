# MicrosoftGraphConversationThread


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**cc_recipients** | [**List[MicrosoftGraphRecipient]**](MicrosoftGraphRecipient.md) | The Cc: recipients for the thread. Returned only on $select. | [optional] 
**has_attachments** | **bool** | Indicates whether any of the posts within this thread has at least one attachment. Returned by default. | [optional] 
**is_locked** | **bool** | Indicates if the thread is locked. Returned by default. | [optional] 
**last_delivered_date_time** | **datetime** | The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.Returned by default. | [optional] 
**preview** | **str** | A short summary from the body of the latest post in this conversation. Returned by default. | [optional] 
**topic** | **str** | The topic of the conversation. This property can be set when the conversation is created, but it cannot be updated. Returned by default. | [optional] 
**to_recipients** | [**List[MicrosoftGraphRecipient]**](MicrosoftGraphRecipient.md) | The To: recipients for the thread. Returned only on $select. | [optional] 
**unique_senders** | **List[str]** | All the users that sent a message to this thread. Returned by default. | [optional] 
**posts** | [**List[MicrosoftGraphPost]**](MicrosoftGraphPost.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_conversation_thread import MicrosoftGraphConversationThread

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphConversationThread from a JSON string
microsoft_graph_conversation_thread_instance = MicrosoftGraphConversationThread.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphConversationThread.to_json())

# convert the object into a dict
microsoft_graph_conversation_thread_dict = microsoft_graph_conversation_thread_instance.to_dict()
# create an instance of MicrosoftGraphConversationThread from a dict
microsoft_graph_conversation_thread_from_dict = MicrosoftGraphConversationThread.from_dict(microsoft_graph_conversation_thread_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


