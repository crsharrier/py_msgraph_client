# MicrosoftGraphMessageRulePredicates


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**body_contains** | **List[Optional[str]]** | Represents the strings that should appear in the body of an incoming message in order for the condition or exception to apply. | [optional] 
**body_or_subject_contains** | **List[Optional[str]]** | Represents the strings that should appear in the body or subject of an incoming message in order for the condition or exception to apply. | [optional] 
**categories** | **List[Optional[str]]** | Represents the categories that an incoming message should be labeled with in order for the condition or exception to apply. | [optional] 
**from_addresses** | [**List[MicrosoftGraphRecipient]**](MicrosoftGraphRecipient.md) | Represents the specific sender email addresses of an incoming message in order for the condition or exception to apply. | [optional] 
**has_attachments** | **bool** | Indicates whether an incoming message must have attachments in order for the condition or exception to apply. | [optional] 
**header_contains** | **List[Optional[str]]** | Represents the strings that appear in the headers of an incoming message in order for the condition or exception to apply. | [optional] 
**importance** | [**MicrosoftGraphImportance**](MicrosoftGraphImportance.md) |  | [optional] 
**is_approval_request** | **bool** | Indicates whether an incoming message must be an approval request in order for the condition or exception to apply. | [optional] 
**is_automatic_forward** | **bool** | Indicates whether an incoming message must be automatically forwarded in order for the condition or exception to apply. | [optional] 
**is_automatic_reply** | **bool** | Indicates whether an incoming message must be an auto reply in order for the condition or exception to apply. | [optional] 
**is_encrypted** | **bool** | Indicates whether an incoming message must be encrypted in order for the condition or exception to apply. | [optional] 
**is_meeting_request** | **bool** | Indicates whether an incoming message must be a meeting request in order for the condition or exception to apply. | [optional] 
**is_meeting_response** | **bool** | Indicates whether an incoming message must be a meeting response in order for the condition or exception to apply. | [optional] 
**is_non_delivery_report** | **bool** | Indicates whether an incoming message must be a non-delivery report in order for the condition or exception to apply. | [optional] 
**is_permission_controlled** | **bool** | Indicates whether an incoming message must be permission controlled (RMS-protected) in order for the condition or exception to apply. | [optional] 
**is_read_receipt** | **bool** | Indicates whether an incoming message must be a read receipt in order for the condition or exception to apply. | [optional] 
**is_signed** | **bool** | Indicates whether an incoming message must be S/MIME-signed in order for the condition or exception to apply. | [optional] 
**is_voicemail** | **bool** | Indicates whether an incoming message must be a voice mail in order for the condition or exception to apply. | [optional] 
**message_action_flag** | [**MicrosoftGraphMessageActionFlag**](MicrosoftGraphMessageActionFlag.md) |  | [optional] 
**not_sent_to_me** | **bool** | Indicates whether the owner of the mailbox must not be a recipient of an incoming message in order for the condition or exception to apply. | [optional] 
**recipient_contains** | **List[Optional[str]]** | Represents the strings that appear in either the toRecipients or ccRecipients properties of an incoming message in order for the condition or exception to apply. | [optional] 
**sender_contains** | **List[Optional[str]]** | Represents the strings that appear in the from property of an incoming message in order for the condition or exception to apply. | [optional] 
**sensitivity** | [**MicrosoftGraphSensitivity**](MicrosoftGraphSensitivity.md) |  | [optional] 
**sent_cc_me** | **bool** | Indicates whether the owner of the mailbox must be in the ccRecipients property of an incoming message in order for the condition or exception to apply. | [optional] 
**sent_only_to_me** | **bool** | Indicates whether the owner of the mailbox must be the only recipient in an incoming message in order for the condition or exception to apply. | [optional] 
**sent_to_addresses** | [**List[MicrosoftGraphRecipient]**](MicrosoftGraphRecipient.md) | Represents the email addresses that an incoming message must have been sent to in order for the condition or exception to apply. | [optional] 
**sent_to_me** | **bool** | Indicates whether the owner of the mailbox must be in the toRecipients property of an incoming message in order for the condition or exception to apply. | [optional] 
**sent_to_or_cc_me** | **bool** | Indicates whether the owner of the mailbox must be in either a toRecipients or ccRecipients property of an incoming message in order for the condition or exception to apply. | [optional] 
**subject_contains** | **List[Optional[str]]** | Represents the strings that appear in the subject of an incoming message in order for the condition or exception to apply. | [optional] 
**within_size_range** | [**MicrosoftGraphSizeRange**](MicrosoftGraphSizeRange.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_message_rule_predicates import MicrosoftGraphMessageRulePredicates

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphMessageRulePredicates from a JSON string
microsoft_graph_message_rule_predicates_instance = MicrosoftGraphMessageRulePredicates.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphMessageRulePredicates.to_json())

# convert the object into a dict
microsoft_graph_message_rule_predicates_dict = microsoft_graph_message_rule_predicates_instance.to_dict()
# create an instance of MicrosoftGraphMessageRulePredicates from a dict
microsoft_graph_message_rule_predicates_from_dict = MicrosoftGraphMessageRulePredicates.from_dict(microsoft_graph_message_rule_predicates_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


