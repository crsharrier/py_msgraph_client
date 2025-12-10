# MicrosoftGraphChatViewpoint


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**is_hidden** | **bool** | Indicates whether the chat is hidden for the current user. | [optional] 
**last_message_read_date_time** | **datetime** | Represents the dateTime up until which the current user has read chatMessages in a specific chat. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_chat_viewpoint import MicrosoftGraphChatViewpoint

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphChatViewpoint from a JSON string
microsoft_graph_chat_viewpoint_instance = MicrosoftGraphChatViewpoint.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphChatViewpoint.to_json())

# convert the object into a dict
microsoft_graph_chat_viewpoint_dict = microsoft_graph_chat_viewpoint_instance.to_dict()
# create an instance of MicrosoftGraphChatViewpoint from a dict
microsoft_graph_chat_viewpoint_from_dict = MicrosoftGraphChatViewpoint.from_dict(microsoft_graph_chat_viewpoint_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


