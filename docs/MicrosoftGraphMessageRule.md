# MicrosoftGraphMessageRule


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**actions** | [**MicrosoftGraphMessageRuleActions**](MicrosoftGraphMessageRuleActions.md) |  | [optional] 
**conditions** | [**MicrosoftGraphMessageRulePredicates**](MicrosoftGraphMessageRulePredicates.md) |  | [optional] 
**display_name** | **str** | The display name of the rule. | [optional] 
**exceptions** | [**MicrosoftGraphMessageRulePredicates**](MicrosoftGraphMessageRulePredicates.md) |  | [optional] 
**has_error** | **bool** | Indicates whether the rule is in an error condition. Read-only. | [optional] 
**is_enabled** | **bool** | Indicates whether the rule is enabled to be applied to messages. | [optional] 
**is_read_only** | **bool** | Indicates if the rule is read-only and cannot be modified or deleted by the rules REST API. | [optional] 
**sequence** | **float** | Indicates the order in which the rule is executed, among other rules. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_message_rule import MicrosoftGraphMessageRule

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphMessageRule from a JSON string
microsoft_graph_message_rule_instance = MicrosoftGraphMessageRule.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphMessageRule.to_json())

# convert the object into a dict
microsoft_graph_message_rule_dict = microsoft_graph_message_rule_instance.to_dict()
# create an instance of MicrosoftGraphMessageRule from a dict
microsoft_graph_message_rule_from_dict = MicrosoftGraphMessageRule.from_dict(microsoft_graph_message_rule_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


