# MicrosoftGraphChatInfo


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message_id** | **str** | The unique identifier of a message in a Microsoft Teams channel. | [optional] 
**reply_chain_message_id** | **str** | The ID of the reply message. | [optional] 
**thread_id** | **str** | The unique identifier for a thread in Microsoft Teams. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_chat_info import MicrosoftGraphChatInfo

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphChatInfo from a JSON string
microsoft_graph_chat_info_instance = MicrosoftGraphChatInfo.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphChatInfo.to_json())

# convert the object into a dict
microsoft_graph_chat_info_dict = microsoft_graph_chat_info_instance.to_dict()
# create an instance of MicrosoftGraphChatInfo from a dict
microsoft_graph_chat_info_from_dict = MicrosoftGraphChatInfo.from_dict(microsoft_graph_chat_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


