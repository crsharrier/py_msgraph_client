# MicrosoftGraphSizeRange


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**maximum_size** | **float** | The maximum size (in kilobytes) that an incoming message must have in order for a condition or exception to apply. | [optional] 
**minimum_size** | **float** | The minimum size (in kilobytes) that an incoming message must have in order for a condition or exception to apply. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_size_range import MicrosoftGraphSizeRange

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphSizeRange from a JSON string
microsoft_graph_size_range_instance = MicrosoftGraphSizeRange.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphSizeRange.to_json())

# convert the object into a dict
microsoft_graph_size_range_dict = microsoft_graph_size_range_instance.to_dict()
# create an instance of MicrosoftGraphSizeRange from a dict
microsoft_graph_size_range_from_dict = MicrosoftGraphSizeRange.from_dict(microsoft_graph_size_range_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


