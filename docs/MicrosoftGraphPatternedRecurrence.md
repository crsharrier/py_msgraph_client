# MicrosoftGraphPatternedRecurrence


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pattern** | [**MicrosoftGraphRecurrencePattern**](MicrosoftGraphRecurrencePattern.md) |  | [optional] 
**range** | [**MicrosoftGraphRecurrenceRange**](MicrosoftGraphRecurrenceRange.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_patterned_recurrence import MicrosoftGraphPatternedRecurrence

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphPatternedRecurrence from a JSON string
microsoft_graph_patterned_recurrence_instance = MicrosoftGraphPatternedRecurrence.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphPatternedRecurrence.to_json())

# convert the object into a dict
microsoft_graph_patterned_recurrence_dict = microsoft_graph_patterned_recurrence_instance.to_dict()
# create an instance of MicrosoftGraphPatternedRecurrence from a dict
microsoft_graph_patterned_recurrence_from_dict = MicrosoftGraphPatternedRecurrence.from_dict(microsoft_graph_patterned_recurrence_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


