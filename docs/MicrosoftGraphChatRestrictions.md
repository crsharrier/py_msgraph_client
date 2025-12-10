# MicrosoftGraphChatRestrictions


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**allow_text_only** | **bool** | Indicates whether only text is allowed in the meeting chat. Optional. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_chat_restrictions import MicrosoftGraphChatRestrictions

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphChatRestrictions from a JSON string
microsoft_graph_chat_restrictions_instance = MicrosoftGraphChatRestrictions.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphChatRestrictions.to_json())

# convert the object into a dict
microsoft_graph_chat_restrictions_dict = microsoft_graph_chat_restrictions_instance.to_dict()
# create an instance of MicrosoftGraphChatRestrictions from a dict
microsoft_graph_chat_restrictions_from_dict = MicrosoftGraphChatRestrictions.from_dict(microsoft_graph_chat_restrictions_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


