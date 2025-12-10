# MicrosoftGraphWorkbookTableSort


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**fields** | [**List[MicrosoftGraphWorkbookSortField]**](MicrosoftGraphWorkbookSortField.md) | The list of the current conditions last used to sort the table. Read-only. | [optional] 
**match_case** | **bool** | Indicates whether the casing impacted the last sort of the table. Read-only. | [optional] 
**method** | **str** | The Chinese character ordering method last used to sort the table. The possible values are: PinYin, StrokeCount. Read-only. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_workbook_table_sort import MicrosoftGraphWorkbookTableSort

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphWorkbookTableSort from a JSON string
microsoft_graph_workbook_table_sort_instance = MicrosoftGraphWorkbookTableSort.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphWorkbookTableSort.to_json())

# convert the object into a dict
microsoft_graph_workbook_table_sort_dict = microsoft_graph_workbook_table_sort_instance.to_dict()
# create an instance of MicrosoftGraphWorkbookTableSort from a dict
microsoft_graph_workbook_table_sort_from_dict = MicrosoftGraphWorkbookTableSort.from_dict(microsoft_graph_workbook_table_sort_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


