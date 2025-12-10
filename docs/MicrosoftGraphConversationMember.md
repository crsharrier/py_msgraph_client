# MicrosoftGraphConversationMember


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**display_name** | **str** | The display name of the user. | [optional] 
**roles** | **List[Optional[str]]** | The roles for that user. This property contains more qualifiers only when relevant - for example, if the member has owner privileges, the roles property contains owner as one of the values. Similarly, if the member is an in-tenant guest, the roles property contains guest as one of the values. A basic member shouldn&#39;t have any values specified in the roles property. An Out-of-tenant external member is assigned the owner role. | [optional] 
**visible_history_start_date_time** | **datetime** | The timestamp denoting how far back a conversation&#39;s history is shared with the conversation member. This property is settable only for members of a chat. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_conversation_member import MicrosoftGraphConversationMember

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphConversationMember from a JSON string
microsoft_graph_conversation_member_instance = MicrosoftGraphConversationMember.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphConversationMember.to_json())

# convert the object into a dict
microsoft_graph_conversation_member_dict = microsoft_graph_conversation_member_instance.to_dict()
# create an instance of MicrosoftGraphConversationMember from a dict
microsoft_graph_conversation_member_from_dict = MicrosoftGraphConversationMember.from_dict(microsoft_graph_conversation_member_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


