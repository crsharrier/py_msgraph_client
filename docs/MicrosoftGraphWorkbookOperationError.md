# MicrosoftGraphWorkbookOperationError


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** | The error code. | [optional] 
**inner_error** | [**MicrosoftGraphWorkbookOperationError**](MicrosoftGraphWorkbookOperationError.md) |  | [optional] 
**message** | **str** | The error message. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_workbook_operation_error import MicrosoftGraphWorkbookOperationError

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphWorkbookOperationError from a JSON string
microsoft_graph_workbook_operation_error_instance = MicrosoftGraphWorkbookOperationError.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphWorkbookOperationError.to_json())

# convert the object into a dict
microsoft_graph_workbook_operation_error_dict = microsoft_graph_workbook_operation_error_instance.to_dict()
# create an instance of MicrosoftGraphWorkbookOperationError from a dict
microsoft_graph_workbook_operation_error_from_dict = MicrosoftGraphWorkbookOperationError.from_dict(microsoft_graph_workbook_operation_error_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


