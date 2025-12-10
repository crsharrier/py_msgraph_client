# MicrosoftGraphWorkbookFilter


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**criteria** | [**MicrosoftGraphWorkbookFilterCriteria**](MicrosoftGraphWorkbookFilterCriteria.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_workbook_filter import MicrosoftGraphWorkbookFilter

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphWorkbookFilter from a JSON string
microsoft_graph_workbook_filter_instance = MicrosoftGraphWorkbookFilter.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphWorkbookFilter.to_json())

# convert the object into a dict
microsoft_graph_workbook_filter_dict = microsoft_graph_workbook_filter_instance.to_dict()
# create an instance of MicrosoftGraphWorkbookFilter from a dict
microsoft_graph_workbook_filter_from_dict = MicrosoftGraphWorkbookFilter.from_dict(microsoft_graph_workbook_filter_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


