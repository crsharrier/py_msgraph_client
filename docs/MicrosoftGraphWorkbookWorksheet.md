# MicrosoftGraphWorkbookWorksheet


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**name** | **str** | The display name of the worksheet. | [optional] 
**position** | **float** | The zero-based position of the worksheet within the workbook. | [optional] 
**visibility** | **str** | The visibility of the worksheet. The possible values are: Visible, Hidden, VeryHidden. | [optional] 
**charts** | [**List[MicrosoftGraphWorkbookChart]**](MicrosoftGraphWorkbookChart.md) | The list of charts that are part of the worksheet. Read-only. | [optional] 
**names** | [**List[MicrosoftGraphWorkbookNamedItem]**](MicrosoftGraphWorkbookNamedItem.md) | The list of names that are associated with the worksheet. Read-only. | [optional] 
**pivot_tables** | [**List[MicrosoftGraphWorkbookPivotTable]**](MicrosoftGraphWorkbookPivotTable.md) | The list of piot tables that are part of the worksheet. | [optional] 
**protection** | [**MicrosoftGraphWorkbookWorksheetProtection**](MicrosoftGraphWorkbookWorksheetProtection.md) |  | [optional] 
**tables** | [**List[MicrosoftGraphWorkbookTable]**](MicrosoftGraphWorkbookTable.md) | The list of tables that are part of the worksheet. Read-only. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_workbook_worksheet import MicrosoftGraphWorkbookWorksheet

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphWorkbookWorksheet from a JSON string
microsoft_graph_workbook_worksheet_instance = MicrosoftGraphWorkbookWorksheet.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphWorkbookWorksheet.to_json())

# convert the object into a dict
microsoft_graph_workbook_worksheet_dict = microsoft_graph_workbook_worksheet_instance.to_dict()
# create an instance of MicrosoftGraphWorkbookWorksheet from a dict
microsoft_graph_workbook_worksheet_from_dict = MicrosoftGraphWorkbookWorksheet.from_dict(microsoft_graph_workbook_worksheet_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


