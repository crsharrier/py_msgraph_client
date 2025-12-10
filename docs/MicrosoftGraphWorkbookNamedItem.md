# MicrosoftGraphWorkbookNamedItem


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**comment** | **str** | The comment associated with this name. | [optional] 
**name** | **str** | The name of the object. Read-only. | [optional] 
**scope** | **str** | Indicates whether the name is scoped to the workbook or to a specific worksheet. Read-only. | [optional] 
**type** | **str** | The type of reference is associated with the name. Possible values are: String, Integer, Double, Boolean, Range. Read-only. | [optional] 
**value** | **Dict[str, object]** |  | [optional] 
**visible** | **bool** | Indicates whether the object is visible. | [optional] 
**worksheet** | [**MicrosoftGraphWorkbookWorksheet**](MicrosoftGraphWorkbookWorksheet.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_workbook_named_item import MicrosoftGraphWorkbookNamedItem

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphWorkbookNamedItem from a JSON string
microsoft_graph_workbook_named_item_instance = MicrosoftGraphWorkbookNamedItem.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphWorkbookNamedItem.to_json())

# convert the object into a dict
microsoft_graph_workbook_named_item_dict = microsoft_graph_workbook_named_item_instance.to_dict()
# create an instance of MicrosoftGraphWorkbookNamedItem from a dict
microsoft_graph_workbook_named_item_from_dict = MicrosoftGraphWorkbookNamedItem.from_dict(microsoft_graph_workbook_named_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


