# MicrosoftGraphWorkbookSortField


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ascending** | **bool** | Represents whether the sorting is done in an ascending fashion. | [optional] 
**color** | **str** | Represents the color that is the target of the condition if the sorting is on font or cell color. | [optional] 
**data_option** | **str** | Represents additional sorting options for this field. The possible values are: Normal, TextAsNumber. | [optional] 
**icon** | [**MicrosoftGraphWorkbookIcon**](MicrosoftGraphWorkbookIcon.md) |  | [optional] 
**key** | **float** | Represents the column (or row, depending on the sort orientation) that the condition is on. Represented as an offset from the first column (or row). | [optional] 
**sort_on** | **str** | Represents the type of sorting of this condition. The possible values are: Value, CellColor, FontColor, Icon. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_workbook_sort_field import MicrosoftGraphWorkbookSortField

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphWorkbookSortField from a JSON string
microsoft_graph_workbook_sort_field_instance = MicrosoftGraphWorkbookSortField.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphWorkbookSortField.to_json())

# convert the object into a dict
microsoft_graph_workbook_sort_field_dict = microsoft_graph_workbook_sort_field_instance.to_dict()
# create an instance of MicrosoftGraphWorkbookSortField from a dict
microsoft_graph_workbook_sort_field_from_dict = MicrosoftGraphWorkbookSortField.from_dict(microsoft_graph_workbook_sort_field_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


