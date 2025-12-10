# MicrosoftGraphODataErrorsMainError


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** |  | 
**message** | **str** |  | 
**target** | **str** |  | [optional] 
**details** | [**List[MicrosoftGraphODataErrorsErrorDetails]**](MicrosoftGraphODataErrorsErrorDetails.md) |  | [optional] 
**inner_error** | **Dict[str, object]** | The structure of this object is service-specific | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_o_data_errors_main_error import MicrosoftGraphODataErrorsMainError

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphODataErrorsMainError from a JSON string
microsoft_graph_o_data_errors_main_error_instance = MicrosoftGraphODataErrorsMainError.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphODataErrorsMainError.to_json())

# convert the object into a dict
microsoft_graph_o_data_errors_main_error_dict = microsoft_graph_o_data_errors_main_error_instance.to_dict()
# create an instance of MicrosoftGraphODataErrorsMainError from a dict
microsoft_graph_o_data_errors_main_error_from_dict = MicrosoftGraphODataErrorsMainError.from_dict(microsoft_graph_o_data_errors_main_error_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


