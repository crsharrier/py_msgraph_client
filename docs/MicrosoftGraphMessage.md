# MicrosoftGraphMessage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**categories** | **List[Optional[str]]** | The categories associated with the item | [optional] 
**change_key** | **str** | Identifies the version of the item. Every time the item is changed, changeKey changes as well. This allows Exchange to apply changes to the correct version of the object. Read-only. | [optional] 
**created_date_time** | **datetime** | The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z | [optional] 
**last_modified_date_time** | **datetime** | The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z | [optional] 
**bcc_recipients** | [**List[MicrosoftGraphRecipient]**](MicrosoftGraphRecipient.md) | The Bcc: recipients for the message. | [optional] 
**body** | [**MicrosoftGraphItemBody**](MicrosoftGraphItemBody.md) |  | [optional] 
**body_preview** | **str** | The first 255 characters of the message body. It is in text format. | [optional] 
**cc_recipients** | [**List[MicrosoftGraphRecipient]**](MicrosoftGraphRecipient.md) | The Cc: recipients for the message. | [optional] 
**conversation_id** | **str** | The ID of the conversation the email belongs to. | [optional] 
**conversation_index** | **str** | Indicates the position of the message within the conversation. | [optional] 
**flag** | [**MicrosoftGraphFollowupFlag**](MicrosoftGraphFollowupFlag.md) |  | [optional] 
**var_from** | [**MicrosoftGraphRecipient**](MicrosoftGraphRecipient.md) |  | [optional] 
**has_attachments** | **bool** | Indicates whether the message has attachments. This property doesn&#39;t include inline attachments, so if a message contains only inline attachments, this property is false. To verify the existence of inline attachments, parse the body property to look for a src attribute, such as &lt;IMG src&#x3D;&#39;cid:image001.jpg@01D26CD8.6C05F070&#39;&gt;. | [optional] 
**importance** | [**MicrosoftGraphImportance**](MicrosoftGraphImportance.md) |  | [optional] 
**inference_classification** | [**MicrosoftGraphInferenceClassificationType**](MicrosoftGraphInferenceClassificationType.md) |  | [optional] 
**internet_message_headers** | [**List[MicrosoftGraphInternetMessageHeader]**](MicrosoftGraphInternetMessageHeader.md) | A collection of message headers defined by RFC5322. The set includes message headers indicating the network path taken by a message from the sender to the recipient. It can also contain custom message headers that hold app data for the message.  Returned only on applying a $select query option. Read-only. | [optional] 
**internet_message_id** | **str** | The message ID in the format specified by RFC2822. | [optional] 
**is_delivery_receipt_requested** | **bool** | Indicates whether a read receipt is requested for the message. | [optional] 
**is_draft** | **bool** | Indicates whether the message is a draft. A message is a draft if it hasn&#39;t been sent yet. | [optional] 
**is_read** | **bool** | Indicates whether the message has been read. | [optional] 
**is_read_receipt_requested** | **bool** | Indicates whether a read receipt is requested for the message. | [optional] 
**parent_folder_id** | **str** | The unique identifier for the message&#39;s parent mailFolder. | [optional] 
**received_date_time** | **datetime** | The date and time the message was received.  The date and time information uses ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z. | [optional] 
**reply_to** | [**List[MicrosoftGraphRecipient]**](MicrosoftGraphRecipient.md) | The email addresses to use when replying. | [optional] 
**sender** | [**MicrosoftGraphRecipient**](MicrosoftGraphRecipient.md) |  | [optional] 
**sent_date_time** | **datetime** | The date and time the message was sent.  The date and time information uses ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z. | [optional] 
**subject** | **str** | The subject of the message. | [optional] 
**to_recipients** | [**List[MicrosoftGraphRecipient]**](MicrosoftGraphRecipient.md) | The To: recipients for the message. | [optional] 
**unique_body** | [**MicrosoftGraphItemBody**](MicrosoftGraphItemBody.md) |  | [optional] 
**web_link** | **str** | The URL to open the message in Outlook on the web.You can append an ispopout argument to the end of the URL to change how the message is displayed. If ispopout is not present or if it is set to 1, then the message is shown in a popout window. If ispopout is set to 0, the browser shows the message in the Outlook on the web review pane.The message opens in the browser if you are signed in to your mailbox via Outlook on the web. You are prompted to sign in if you are not already signed in with the browser.This URL cannot be accessed from within an iFrame. | [optional] 
**attachments** | [**List[MicrosoftGraphAttachment]**](MicrosoftGraphAttachment.md) | The fileAttachment and itemAttachment attachments for the message. | [optional] 
**extensions** | [**List[MicrosoftGraphExtension]**](MicrosoftGraphExtension.md) | The collection of open extensions defined for the message. Nullable. | [optional] 
**multi_value_extended_properties** | [**List[MicrosoftGraphMultiValueLegacyExtendedProperty]**](MicrosoftGraphMultiValueLegacyExtendedProperty.md) | The collection of multi-value extended properties defined for the message. Nullable. | [optional] 
**single_value_extended_properties** | [**List[MicrosoftGraphSingleValueLegacyExtendedProperty]**](MicrosoftGraphSingleValueLegacyExtendedProperty.md) | The collection of single-value extended properties defined for the message. Nullable. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_message import MicrosoftGraphMessage

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphMessage from a JSON string
microsoft_graph_message_instance = MicrosoftGraphMessage.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphMessage.to_json())

# convert the object into a dict
microsoft_graph_message_dict = microsoft_graph_message_instance.to_dict()
# create an instance of MicrosoftGraphMessage from a dict
microsoft_graph_message_from_dict = MicrosoftGraphMessage.from_dict(microsoft_graph_message_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


