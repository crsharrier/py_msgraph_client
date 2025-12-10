# MicrosoftGraphWorkbookTableRow


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**index** | **float** | The index of the row within the rows collection of the table. Zero-based. Read-only. | [optional] 
**values** | **Dict[str, object]** |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_workbook_table_row import MicrosoftGraphWorkbookTableRow

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphWorkbookTableRow from a JSON string
microsoft_graph_workbook_table_row_instance = MicrosoftGraphWorkbookTableRow.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphWorkbookTableRow.to_json())

# convert the object into a dict
microsoft_graph_workbook_table_row_dict = microsoft_graph_workbook_table_row_instance.to_dict()
# create an instance of MicrosoftGraphWorkbookTableRow from a dict
microsoft_graph_workbook_table_row_from_dict = MicrosoftGraphWorkbookTableRow.from_dict(microsoft_graph_workbook_table_row_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


