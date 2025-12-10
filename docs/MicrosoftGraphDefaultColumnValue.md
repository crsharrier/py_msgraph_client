# MicrosoftGraphDefaultColumnValue


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**formula** | **str** | The formula used to compute the default value for the column. | [optional] 
**value** | **str** | The direct value to use as the default value for the column. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_default_column_value import MicrosoftGraphDefaultColumnValue

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphDefaultColumnValue from a JSON string
microsoft_graph_default_column_value_instance = MicrosoftGraphDefaultColumnValue.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphDefaultColumnValue.to_json())

# convert the object into a dict
microsoft_graph_default_column_value_dict = microsoft_graph_default_column_value_instance.to_dict()
# create an instance of MicrosoftGraphDefaultColumnValue from a dict
microsoft_graph_default_column_value_from_dict = MicrosoftGraphDefaultColumnValue.from_dict(microsoft_graph_default_column_value_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


