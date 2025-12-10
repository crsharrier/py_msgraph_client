# MicrosoftGraphMessageRuleActions


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**assign_categories** | **List[Optional[str]]** | A list of categories to be assigned to a message. | [optional] 
**copy_to_folder** | **str** | The ID of a folder that a message is to be copied to. | [optional] 
**delete** | **bool** | Indicates whether a message should be moved to the Deleted Items folder. | [optional] 
**forward_as_attachment_to** | [**List[MicrosoftGraphRecipient]**](MicrosoftGraphRecipient.md) | The email addresses of the recipients to which a message should be forwarded as an attachment. | [optional] 
**forward_to** | [**List[MicrosoftGraphRecipient]**](MicrosoftGraphRecipient.md) | The email addresses of the recipients to which a message should be forwarded. | [optional] 
**mark_as_read** | **bool** | Indicates whether a message should be marked as read. | [optional] 
**mark_importance** | [**MicrosoftGraphImportance**](MicrosoftGraphImportance.md) |  | [optional] 
**move_to_folder** | **str** | The ID of the folder that a message will be moved to. | [optional] 
**permanent_delete** | **bool** | Indicates whether a message should be permanently deleted and not saved to the Deleted Items folder. | [optional] 
**redirect_to** | [**List[MicrosoftGraphRecipient]**](MicrosoftGraphRecipient.md) | The email addresses to which a message should be redirected. | [optional] 
**stop_processing_rules** | **bool** | Indicates whether subsequent rules should be evaluated. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_message_rule_actions import MicrosoftGraphMessageRuleActions

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphMessageRuleActions from a JSON string
microsoft_graph_message_rule_actions_instance = MicrosoftGraphMessageRuleActions.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphMessageRuleActions.to_json())

# convert the object into a dict
microsoft_graph_message_rule_actions_dict = microsoft_graph_message_rule_actions_instance.to_dict()
# create an instance of MicrosoftGraphMessageRuleActions from a dict
microsoft_graph_message_rule_actions_from_dict = MicrosoftGraphMessageRuleActions.from_dict(microsoft_graph_message_rule_actions_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


