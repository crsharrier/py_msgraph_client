# MicrosoftGraphWorkbookChartPointFormat


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**fill** | [**MicrosoftGraphWorkbookChartFill**](MicrosoftGraphWorkbookChartFill.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_workbook_chart_point_format import MicrosoftGraphWorkbookChartPointFormat

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphWorkbookChartPointFormat from a JSON string
microsoft_graph_workbook_chart_point_format_instance = MicrosoftGraphWorkbookChartPointFormat.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphWorkbookChartPointFormat.to_json())

# convert the object into a dict
microsoft_graph_workbook_chart_point_format_dict = microsoft_graph_workbook_chart_point_format_instance.to_dict()
# create an instance of MicrosoftGraphWorkbookChartPointFormat from a dict
microsoft_graph_workbook_chart_point_format_from_dict = MicrosoftGraphWorkbookChartPointFormat.from_dict(microsoft_graph_workbook_chart_point_format_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


