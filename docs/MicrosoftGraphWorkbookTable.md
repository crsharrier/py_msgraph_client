# MicrosoftGraphWorkbookTable


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**highlight_first_column** | **bool** | Indicates whether the first column contains special formatting. | [optional] 
**highlight_last_column** | **bool** | Indicates whether the last column contains special formatting. | [optional] 
**legacy_id** | **str** | A legacy identifier used in older Excel clients. The value of the identifier remains the same even when the table is renamed. This property should be interpreted as an opaque string value and shouldn&#39;t be parsed to any other type. Read-only. | [optional] 
**name** | **str** | The name of the table. | [optional] 
**show_banded_columns** | **bool** | Indicates whether the columns show banded formatting in which odd columns are highlighted differently from even ones to make reading the table easier. | [optional] 
**show_banded_rows** | **bool** | Indicates whether the rows show banded formatting in which odd rows are highlighted differently from even ones to make reading the table easier. | [optional] 
**show_filter_button** | **bool** | Indicates whether the filter buttons are visible at the top of each column header. Setting this is only allowed if the table contains a header row. | [optional] 
**show_headers** | **bool** | Indicates whether the header row is visible or not. This value can be set to show or remove the header row. | [optional] 
**show_totals** | **bool** | Indicates whether the total row is visible or not. This value can be set to show or remove the total row. | [optional] 
**style** | **str** | A constant value that represents the Table style. Possible values are: TableStyleLight1 through TableStyleLight21, TableStyleMedium1 through TableStyleMedium28, TableStyleStyleDark1 through TableStyleStyleDark11. A custom user-defined style present in the workbook can also be specified. | [optional] 
**columns** | [**List[MicrosoftGraphWorkbookTableColumn]**](MicrosoftGraphWorkbookTableColumn.md) | The list of all the columns in the table. Read-only. | [optional] 
**rows** | [**List[MicrosoftGraphWorkbookTableRow]**](MicrosoftGraphWorkbookTableRow.md) | The list of all the rows in the table. Read-only. | [optional] 
**sort** | [**MicrosoftGraphWorkbookTableSort**](MicrosoftGraphWorkbookTableSort.md) |  | [optional] 
**worksheet** | [**MicrosoftGraphWorkbookWorksheet**](MicrosoftGraphWorkbookWorksheet.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_workbook_table import MicrosoftGraphWorkbookTable

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphWorkbookTable from a JSON string
microsoft_graph_workbook_table_instance = MicrosoftGraphWorkbookTable.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphWorkbookTable.to_json())

# convert the object into a dict
microsoft_graph_workbook_table_dict = microsoft_graph_workbook_table_instance.to_dict()
# create an instance of MicrosoftGraphWorkbookTable from a dict
microsoft_graph_workbook_table_from_dict = MicrosoftGraphWorkbookTable.from_dict(microsoft_graph_workbook_table_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


