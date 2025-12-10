# MicrosoftGraphWorkbookChartAxes


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**category_axis** | [**MicrosoftGraphWorkbookChartAxis**](MicrosoftGraphWorkbookChartAxis.md) |  | [optional] 
**series_axis** | [**MicrosoftGraphWorkbookChartAxis**](MicrosoftGraphWorkbookChartAxis.md) |  | [optional] 
**value_axis** | [**MicrosoftGraphWorkbookChartAxis**](MicrosoftGraphWorkbookChartAxis.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_workbook_chart_axes import MicrosoftGraphWorkbookChartAxes

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphWorkbookChartAxes from a JSON string
microsoft_graph_workbook_chart_axes_instance = MicrosoftGraphWorkbookChartAxes.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphWorkbookChartAxes.to_json())

# convert the object into a dict
microsoft_graph_workbook_chart_axes_dict = microsoft_graph_workbook_chart_axes_instance.to_dict()
# create an instance of MicrosoftGraphWorkbookChartAxes from a dict
microsoft_graph_workbook_chart_axes_from_dict = MicrosoftGraphWorkbookChartAxes.from_dict(microsoft_graph_workbook_chart_axes_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


