# MicrosoftGraphChatMessageAttachment


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**content** | **str** | The content of the attachment. If the attachment is a rich card, set the property to the rich card object. This property and contentUrl are mutually exclusive. | [optional] 
**content_type** | **str** | The media type of the content attachment. The possible values are: reference: The attachment is a link to another file. Populate the contentURL with the link to the object.forwardedMessageReference: The attachment is a reference to a forwarded message. Populate the content with the original message context.Any contentType that is supported by the Bot Framework&#39;s Attachment object.application/vnd.microsoft.card.codesnippet: A code snippet. application/vnd.microsoft.card.announcement: An announcement header. | [optional] 
**content_url** | **str** | The URL for the content of the attachment. | [optional] 
**id** | **str** | Read-only. The unique ID of the attachment. | [optional] 
**name** | **str** | The name of the attachment. | [optional] 
**teams_app_id** | **str** | The ID of the Teams app that is associated with the attachment. The property is used to attribute a Teams message card to the specified app. | [optional] 
**thumbnail_url** | **str** | The URL to a thumbnail image that the channel can use if it supports using an alternative, smaller form of content or contentUrl. For example, if you set contentType to application/word and set contentUrl to the location of the Word document, you might include a thumbnail image that represents the document. The channel could display the thumbnail image instead of the document. When the user selects the image, the channel would open the document. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_chat_message_attachment import MicrosoftGraphChatMessageAttachment

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphChatMessageAttachment from a JSON string
microsoft_graph_chat_message_attachment_instance = MicrosoftGraphChatMessageAttachment.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphChatMessageAttachment.to_json())

# convert the object into a dict
microsoft_graph_chat_message_attachment_dict = microsoft_graph_chat_message_attachment_instance.to_dict()
# create an instance of MicrosoftGraphChatMessageAttachment from a dict
microsoft_graph_chat_message_attachment_from_dict = MicrosoftGraphChatMessageAttachment.from_dict(microsoft_graph_chat_message_attachment_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


