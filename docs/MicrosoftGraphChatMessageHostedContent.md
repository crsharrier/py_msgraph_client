# MicrosoftGraphChatMessageHostedContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**content_bytes** | **str** | Write only. Bytes for the hosted content (such as images). | [optional] 
**content_type** | **str** | Write only. Content type. such as image/png, image/jpg. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_chat_message_hosted_content import MicrosoftGraphChatMessageHostedContent

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphChatMessageHostedContent from a JSON string
microsoft_graph_chat_message_hosted_content_instance = MicrosoftGraphChatMessageHostedContent.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphChatMessageHostedContent.to_json())

# convert the object into a dict
microsoft_graph_chat_message_hosted_content_dict = microsoft_graph_chat_message_hosted_content_instance.to_dict()
# create an instance of MicrosoftGraphChatMessageHostedContent from a dict
microsoft_graph_chat_message_hosted_content_from_dict = MicrosoftGraphChatMessageHostedContent.from_dict(microsoft_graph_chat_message_hosted_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


