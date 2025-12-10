# MicrosoftGraphChatMessageFromIdentitySet


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**application** | [**MicrosoftGraphIdentity**](MicrosoftGraphIdentity.md) |  | [optional] 
**device** | [**MicrosoftGraphIdentity**](MicrosoftGraphIdentity.md) |  | [optional] 
**user** | [**MicrosoftGraphIdentity**](MicrosoftGraphIdentity.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_chat_message_from_identity_set import MicrosoftGraphChatMessageFromIdentitySet

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphChatMessageFromIdentitySet from a JSON string
microsoft_graph_chat_message_from_identity_set_instance = MicrosoftGraphChatMessageFromIdentitySet.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphChatMessageFromIdentitySet.to_json())

# convert the object into a dict
microsoft_graph_chat_message_from_identity_set_dict = microsoft_graph_chat_message_from_identity_set_instance.to_dict()
# create an instance of MicrosoftGraphChatMessageFromIdentitySet from a dict
microsoft_graph_chat_message_from_identity_set_from_dict = MicrosoftGraphChatMessageFromIdentitySet.from_dict(microsoft_graph_chat_message_from_identity_set_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


