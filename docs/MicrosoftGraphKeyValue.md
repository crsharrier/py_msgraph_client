# MicrosoftGraphKeyValue


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **str** | Key for the key-value pair. | [optional] 
**value** | **str** | Value for the key-value pair. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_key_value import MicrosoftGraphKeyValue

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphKeyValue from a JSON string
microsoft_graph_key_value_instance = MicrosoftGraphKeyValue.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphKeyValue.to_json())

# convert the object into a dict
microsoft_graph_key_value_dict = microsoft_graph_key_value_instance.to_dict()
# create an instance of MicrosoftGraphKeyValue from a dict
microsoft_graph_key_value_from_dict = MicrosoftGraphKeyValue.from_dict(microsoft_graph_key_value_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


