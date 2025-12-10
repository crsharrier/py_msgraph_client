# MicrosoftGraphPinnedChatMessageInfo


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**message** | [**MicrosoftGraphChatMessage**](MicrosoftGraphChatMessage.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_pinned_chat_message_info import MicrosoftGraphPinnedChatMessageInfo

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphPinnedChatMessageInfo from a JSON string
microsoft_graph_pinned_chat_message_info_instance = MicrosoftGraphPinnedChatMessageInfo.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphPinnedChatMessageInfo.to_json())

# convert the object into a dict
microsoft_graph_pinned_chat_message_info_dict = microsoft_graph_pinned_chat_message_info_instance.to_dict()
# create an instance of MicrosoftGraphPinnedChatMessageInfo from a dict
microsoft_graph_pinned_chat_message_info_from_dict = MicrosoftGraphPinnedChatMessageInfo.from_dict(microsoft_graph_pinned_chat_message_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


