# MicrosoftGraphWorkbookChartAxisTitleFormat


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**font** | [**MicrosoftGraphWorkbookChartFont**](MicrosoftGraphWorkbookChartFont.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_workbook_chart_axis_title_format import MicrosoftGraphWorkbookChartAxisTitleFormat

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphWorkbookChartAxisTitleFormat from a JSON string
microsoft_graph_workbook_chart_axis_title_format_instance = MicrosoftGraphWorkbookChartAxisTitleFormat.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphWorkbookChartAxisTitleFormat.to_json())

# convert the object into a dict
microsoft_graph_workbook_chart_axis_title_format_dict = microsoft_graph_workbook_chart_axis_title_format_instance.to_dict()
# create an instance of MicrosoftGraphWorkbookChartAxisTitleFormat from a dict
microsoft_graph_workbook_chart_axis_title_format_from_dict = MicrosoftGraphWorkbookChartAxisTitleFormat.from_dict(microsoft_graph_workbook_chart_axis_title_format_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


