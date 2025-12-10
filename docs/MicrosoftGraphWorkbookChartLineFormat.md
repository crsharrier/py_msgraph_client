# MicrosoftGraphWorkbookChartLineFormat


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**color** | **str** | The HTML color code that represents the color of lines in the chart. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_workbook_chart_line_format import MicrosoftGraphWorkbookChartLineFormat

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphWorkbookChartLineFormat from a JSON string
microsoft_graph_workbook_chart_line_format_instance = MicrosoftGraphWorkbookChartLineFormat.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphWorkbookChartLineFormat.to_json())

# convert the object into a dict
microsoft_graph_workbook_chart_line_format_dict = microsoft_graph_workbook_chart_line_format_instance.to_dict()
# create an instance of MicrosoftGraphWorkbookChartLineFormat from a dict
microsoft_graph_workbook_chart_line_format_from_dict = MicrosoftGraphWorkbookChartLineFormat.from_dict(microsoft_graph_workbook_chart_line_format_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


