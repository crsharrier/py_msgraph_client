# MicrosoftGraphODataErrorsErrorDetails


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** |  | 
**message** | **str** |  | 
**target** | **str** |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_o_data_errors_error_details import MicrosoftGraphODataErrorsErrorDetails

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphODataErrorsErrorDetails from a JSON string
microsoft_graph_o_data_errors_error_details_instance = MicrosoftGraphODataErrorsErrorDetails.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphODataErrorsErrorDetails.to_json())

# convert the object into a dict
microsoft_graph_o_data_errors_error_details_dict = microsoft_graph_o_data_errors_error_details_instance.to_dict()
# create an instance of MicrosoftGraphODataErrorsErrorDetails from a dict
microsoft_graph_o_data_errors_error_details_from_dict = MicrosoftGraphODataErrorsErrorDetails.from_dict(microsoft_graph_o_data_errors_error_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


