# MicrosoftGraphWorkbookOperation


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**error** | [**MicrosoftGraphWorkbookOperationError**](MicrosoftGraphWorkbookOperationError.md) |  | [optional] 
**resource_location** | **str** | The resource URI for the result. | [optional] 
**status** | [**MicrosoftGraphWorkbookOperationStatus**](MicrosoftGraphWorkbookOperationStatus.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_workbook_operation import MicrosoftGraphWorkbookOperation

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphWorkbookOperation from a JSON string
microsoft_graph_workbook_operation_instance = MicrosoftGraphWorkbookOperation.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphWorkbookOperation.to_json())

# convert the object into a dict
microsoft_graph_workbook_operation_dict = microsoft_graph_workbook_operation_instance.to_dict()
# create an instance of MicrosoftGraphWorkbookOperation from a dict
microsoft_graph_workbook_operation_from_dict = MicrosoftGraphWorkbookOperation.from_dict(microsoft_graph_workbook_operation_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


