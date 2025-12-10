# MicrosoftGraphIntegerRange


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**end** | **float** | The inclusive upper bound of the integer range. | [optional] 
**start** | **float** | The inclusive lower bound of the integer range. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_integer_range import MicrosoftGraphIntegerRange

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphIntegerRange from a JSON string
microsoft_graph_integer_range_instance = MicrosoftGraphIntegerRange.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphIntegerRange.to_json())

# convert the object into a dict
microsoft_graph_integer_range_dict = microsoft_graph_integer_range_instance.to_dict()
# create an instance of MicrosoftGraphIntegerRange from a dict
microsoft_graph_integer_range_from_dict = MicrosoftGraphIntegerRange.from_dict(microsoft_graph_integer_range_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


