# MicrosoftGraphWorkbookTableColumn


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**index** | **float** | The index of the column within the columns collection of the table. Zero-indexed. Read-only. | [optional] 
**name** | **str** | The name of the table column. | [optional] 
**values** | **Dict[str, object]** |  | [optional] 
**filter** | [**MicrosoftGraphWorkbookFilter**](MicrosoftGraphWorkbookFilter.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_workbook_table_column import MicrosoftGraphWorkbookTableColumn

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphWorkbookTableColumn from a JSON string
microsoft_graph_workbook_table_column_instance = MicrosoftGraphWorkbookTableColumn.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphWorkbookTableColumn.to_json())

# convert the object into a dict
microsoft_graph_workbook_table_column_dict = microsoft_graph_workbook_table_column_instance.to_dict()
# create an instance of MicrosoftGraphWorkbookTableColumn from a dict
microsoft_graph_workbook_table_column_from_dict = MicrosoftGraphWorkbookTableColumn.from_dict(microsoft_graph_workbook_table_column_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


