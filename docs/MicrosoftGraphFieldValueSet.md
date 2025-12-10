# MicrosoftGraphFieldValueSet


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_field_value_set import MicrosoftGraphFieldValueSet

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphFieldValueSet from a JSON string
microsoft_graph_field_value_set_instance = MicrosoftGraphFieldValueSet.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphFieldValueSet.to_json())

# convert the object into a dict
microsoft_graph_field_value_set_dict = microsoft_graph_field_value_set_instance.to_dict()
# create an instance of MicrosoftGraphFieldValueSet from a dict
microsoft_graph_field_value_set_from_dict = MicrosoftGraphFieldValueSet.from_dict(microsoft_graph_field_value_set_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


