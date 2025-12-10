# MicrosoftGraphChatMessagePolicyViolation


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**dlp_action** | [**MicrosoftGraphChatMessagePolicyViolationDlpActionTypes**](MicrosoftGraphChatMessagePolicyViolationDlpActionTypes.md) |  | [optional] 
**justification_text** | **str** | Justification text provided by the sender of the message when overriding a policy violation. | [optional] 
**policy_tip** | [**MicrosoftGraphChatMessagePolicyViolationPolicyTip**](MicrosoftGraphChatMessagePolicyViolationPolicyTip.md) |  | [optional] 
**user_action** | [**MicrosoftGraphChatMessagePolicyViolationUserActionTypes**](MicrosoftGraphChatMessagePolicyViolationUserActionTypes.md) |  | [optional] 
**verdict_details** | [**MicrosoftGraphChatMessagePolicyViolationVerdictDetailsTypes**](MicrosoftGraphChatMessagePolicyViolationVerdictDetailsTypes.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_chat_message_policy_violation import MicrosoftGraphChatMessagePolicyViolation

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphChatMessagePolicyViolation from a JSON string
microsoft_graph_chat_message_policy_violation_instance = MicrosoftGraphChatMessagePolicyViolation.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphChatMessagePolicyViolation.to_json())

# convert the object into a dict
microsoft_graph_chat_message_policy_violation_dict = microsoft_graph_chat_message_policy_violation_instance.to_dict()
# create an instance of MicrosoftGraphChatMessagePolicyViolation from a dict
microsoft_graph_chat_message_policy_violation_from_dict = MicrosoftGraphChatMessagePolicyViolation.from_dict(microsoft_graph_chat_message_policy_violation_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


