# MicrosoftGraphChatMessagePolicyViolationPolicyTip


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**compliance_url** | **str** | The URL a user can visit to read about the data loss prevention policies for the organization. (ie, policies about what users shouldn&#39;t say in chats) | [optional] 
**general_text** | **str** | Explanatory text shown to the sender of the message. | [optional] 
**matched_condition_descriptions** | **List[Optional[str]]** | The list of improper data in the message that was detected by the data loss prevention app. Each DLP app defines its own conditions, examples include &#39;Credit Card Number&#39; and &#39;Social Security Number&#39;. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_chat_message_policy_violation_policy_tip import MicrosoftGraphChatMessagePolicyViolationPolicyTip

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphChatMessagePolicyViolationPolicyTip from a JSON string
microsoft_graph_chat_message_policy_violation_policy_tip_instance = MicrosoftGraphChatMessagePolicyViolationPolicyTip.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphChatMessagePolicyViolationPolicyTip.to_json())

# convert the object into a dict
microsoft_graph_chat_message_policy_violation_policy_tip_dict = microsoft_graph_chat_message_policy_violation_policy_tip_instance.to_dict()
# create an instance of MicrosoftGraphChatMessagePolicyViolationPolicyTip from a dict
microsoft_graph_chat_message_policy_violation_policy_tip_from_dict = MicrosoftGraphChatMessagePolicyViolationPolicyTip.from_dict(microsoft_graph_chat_message_policy_violation_policy_tip_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


