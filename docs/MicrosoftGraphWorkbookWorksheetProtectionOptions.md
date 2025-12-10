# MicrosoftGraphWorkbookWorksheetProtectionOptions


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**allow_auto_filter** | **bool** | Indicates whether the worksheet protection option to allow the use of the autofilter feature is enabled. | [optional] 
**allow_delete_columns** | **bool** | Indicates whether the worksheet protection option to allow deleting columns is enabled. | [optional] 
**allow_delete_rows** | **bool** | Indicates whether the worksheet protection option to allow deleting rows is enabled. | [optional] 
**allow_format_cells** | **bool** | Indicates whether the worksheet protection option to allow formatting cells is enabled. | [optional] 
**allow_format_columns** | **bool** | Indicates whether the worksheet protection option to allow formatting columns is enabled. | [optional] 
**allow_format_rows** | **bool** | Indicates whether the worksheet protection option to allow formatting rows is enabled. | [optional] 
**allow_insert_columns** | **bool** | Indicates whether the worksheet protection option to allow inserting columns is enabled. | [optional] 
**allow_insert_hyperlinks** | **bool** | Indicates whether the worksheet protection option to allow inserting hyperlinks is enabled. | [optional] 
**allow_insert_rows** | **bool** | Indicates whether the worksheet protection option to allow inserting rows is enabled. | [optional] 
**allow_pivot_tables** | **bool** | Indicates whether the worksheet protection option to allow the use of the pivot table feature is enabled. | [optional] 
**allow_sort** | **bool** | Indicates whether the worksheet protection option to allow the use of the sort feature is enabled. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_workbook_worksheet_protection_options import MicrosoftGraphWorkbookWorksheetProtectionOptions

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphWorkbookWorksheetProtectionOptions from a JSON string
microsoft_graph_workbook_worksheet_protection_options_instance = MicrosoftGraphWorkbookWorksheetProtectionOptions.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphWorkbookWorksheetProtectionOptions.to_json())

# convert the object into a dict
microsoft_graph_workbook_worksheet_protection_options_dict = microsoft_graph_workbook_worksheet_protection_options_instance.to_dict()
# create an instance of MicrosoftGraphWorkbookWorksheetProtectionOptions from a dict
microsoft_graph_workbook_worksheet_protection_options_from_dict = MicrosoftGraphWorkbookWorksheetProtectionOptions.from_dict(microsoft_graph_workbook_worksheet_protection_options_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


