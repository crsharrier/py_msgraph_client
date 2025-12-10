# MicrosoftGraphOperationError


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** | Operation error code. | [optional] 
**message** | **str** | Operation error message. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_operation_error import MicrosoftGraphOperationError

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphOperationError from a JSON string
microsoft_graph_operation_error_instance = MicrosoftGraphOperationError.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphOperationError.to_json())

# convert the object into a dict
microsoft_graph_operation_error_dict = microsoft_graph_operation_error_instance.to_dict()
# create an instance of MicrosoftGraphOperationError from a dict
microsoft_graph_operation_error_from_dict = MicrosoftGraphOperationError.from_dict(microsoft_graph_operation_error_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


