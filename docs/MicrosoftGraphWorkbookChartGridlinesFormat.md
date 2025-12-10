# MicrosoftGraphWorkbookChartGridlinesFormat


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**line** | [**MicrosoftGraphWorkbookChartLineFormat**](MicrosoftGraphWorkbookChartLineFormat.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_workbook_chart_gridlines_format import MicrosoftGraphWorkbookChartGridlinesFormat

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphWorkbookChartGridlinesFormat from a JSON string
microsoft_graph_workbook_chart_gridlines_format_instance = MicrosoftGraphWorkbookChartGridlinesFormat.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphWorkbookChartGridlinesFormat.to_json())

# convert the object into a dict
microsoft_graph_workbook_chart_gridlines_format_dict = microsoft_graph_workbook_chart_gridlines_format_instance.to_dict()
# create an instance of MicrosoftGraphWorkbookChartGridlinesFormat from a dict
microsoft_graph_workbook_chart_gridlines_format_from_dict = MicrosoftGraphWorkbookChartGridlinesFormat.from_dict(microsoft_graph_workbook_chart_gridlines_format_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


