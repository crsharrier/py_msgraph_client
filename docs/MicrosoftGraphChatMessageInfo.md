# MicrosoftGraphChatMessageInfo


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**body** | [**MicrosoftGraphItemBody**](MicrosoftGraphItemBody.md) |  | [optional] 
**created_date_time** | **datetime** | Date time object representing the time at which message was created. | [optional] 
**event_detail** | **Dict[str, object]** |  | [optional] 
**var_from** | [**MicrosoftGraphChatMessageFromIdentitySet**](MicrosoftGraphChatMessageFromIdentitySet.md) |  | [optional] 
**is_deleted** | **bool** | If set to true, the original message has been deleted. | [optional] 
**message_type** | [**MicrosoftGraphChatMessageType**](MicrosoftGraphChatMessageType.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_chat_message_info import MicrosoftGraphChatMessageInfo

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphChatMessageInfo from a JSON string
microsoft_graph_chat_message_info_instance = MicrosoftGraphChatMessageInfo.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphChatMessageInfo.to_json())

# convert the object into a dict
microsoft_graph_chat_message_info_dict = microsoft_graph_chat_message_info_instance.to_dict()
# create an instance of MicrosoftGraphChatMessageInfo from a dict
microsoft_graph_chat_message_info_from_dict = MicrosoftGraphChatMessageInfo.from_dict(microsoft_graph_chat_message_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


