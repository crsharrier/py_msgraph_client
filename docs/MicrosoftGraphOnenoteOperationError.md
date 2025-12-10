# MicrosoftGraphOnenoteOperationError


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** | The error code. | [optional] 
**message** | **str** | The error message. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_onenote_operation_error import MicrosoftGraphOnenoteOperationError

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphOnenoteOperationError from a JSON string
microsoft_graph_onenote_operation_error_instance = MicrosoftGraphOnenoteOperationError.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphOnenoteOperationError.to_json())

# convert the object into a dict
microsoft_graph_onenote_operation_error_dict = microsoft_graph_onenote_operation_error_instance.to_dict()
# create an instance of MicrosoftGraphOnenoteOperationError from a dict
microsoft_graph_onenote_operation_error_from_dict = MicrosoftGraphOnenoteOperationError.from_dict(microsoft_graph_onenote_operation_error_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


