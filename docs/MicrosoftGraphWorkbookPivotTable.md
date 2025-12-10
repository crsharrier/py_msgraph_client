# MicrosoftGraphWorkbookPivotTable


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**name** | **str** | The name of the pivot table. | [optional] 
**worksheet** | [**MicrosoftGraphWorkbookWorksheet**](MicrosoftGraphWorkbookWorksheet.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_workbook_pivot_table import MicrosoftGraphWorkbookPivotTable

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphWorkbookPivotTable from a JSON string
microsoft_graph_workbook_pivot_table_instance = MicrosoftGraphWorkbookPivotTable.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphWorkbookPivotTable.to_json())

# convert the object into a dict
microsoft_graph_workbook_pivot_table_dict = microsoft_graph_workbook_pivot_table_instance.to_dict()
# create an instance of MicrosoftGraphWorkbookPivotTable from a dict
microsoft_graph_workbook_pivot_table_from_dict = MicrosoftGraphWorkbookPivotTable.from_dict(microsoft_graph_workbook_pivot_table_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


