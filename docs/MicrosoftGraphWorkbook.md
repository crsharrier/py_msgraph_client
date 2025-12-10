# MicrosoftGraphWorkbook


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**application** | [**MicrosoftGraphWorkbookApplication**](MicrosoftGraphWorkbookApplication.md) |  | [optional] 
**comments** | [**List[MicrosoftGraphWorkbookComment]**](MicrosoftGraphWorkbookComment.md) | Represents a collection of comments in a workbook. | [optional] 
**functions** | [**MicrosoftGraphWorkbookFunctions**](MicrosoftGraphWorkbookFunctions.md) |  | [optional] 
**names** | [**List[MicrosoftGraphWorkbookNamedItem]**](MicrosoftGraphWorkbookNamedItem.md) | Represents a collection of workbooks scoped named items (named ranges and constants). Read-only. | [optional] 
**operations** | [**List[MicrosoftGraphWorkbookOperation]**](MicrosoftGraphWorkbookOperation.md) | The status of workbook operations. Getting an operation collection is not supported, but you can get the status of a long-running operation if the Location header is returned in the response. Read-only. | [optional] 
**tables** | [**List[MicrosoftGraphWorkbookTable]**](MicrosoftGraphWorkbookTable.md) | Represents a collection of tables associated with the workbook. Read-only. | [optional] 
**worksheets** | [**List[MicrosoftGraphWorkbookWorksheet]**](MicrosoftGraphWorkbookWorksheet.md) | Represents a collection of worksheets associated with the workbook. Read-only. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_workbook import MicrosoftGraphWorkbook

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphWorkbook from a JSON string
microsoft_graph_workbook_instance = MicrosoftGraphWorkbook.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphWorkbook.to_json())

# convert the object into a dict
microsoft_graph_workbook_dict = microsoft_graph_workbook_instance.to_dict()
# create an instance of MicrosoftGraphWorkbook from a dict
microsoft_graph_workbook_from_dict = MicrosoftGraphWorkbook.from_dict(microsoft_graph_workbook_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


