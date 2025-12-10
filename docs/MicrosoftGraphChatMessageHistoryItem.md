# MicrosoftGraphChatMessageHistoryItem


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**actions** | [**MicrosoftGraphChatMessageActions**](MicrosoftGraphChatMessageActions.md) |  | [optional] 
**modified_date_time** | **datetime** | The date and time when the message was modified. | [optional] 
**reaction** | [**MicrosoftGraphChatMessageReaction**](MicrosoftGraphChatMessageReaction.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_chat_message_history_item import MicrosoftGraphChatMessageHistoryItem

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphChatMessageHistoryItem from a JSON string
microsoft_graph_chat_message_history_item_instance = MicrosoftGraphChatMessageHistoryItem.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphChatMessageHistoryItem.to_json())

# convert the object into a dict
microsoft_graph_chat_message_history_item_dict = microsoft_graph_chat_message_history_item_instance.to_dict()
# create an instance of MicrosoftGraphChatMessageHistoryItem from a dict
microsoft_graph_chat_message_history_item_from_dict = MicrosoftGraphChatMessageHistoryItem.from_dict(microsoft_graph_chat_message_history_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


