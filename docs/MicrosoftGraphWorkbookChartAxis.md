# MicrosoftGraphWorkbookChartAxis


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**major_unit** | **Dict[str, object]** |  | [optional] 
**maximum** | **Dict[str, object]** |  | [optional] 
**minimum** | **Dict[str, object]** |  | [optional] 
**minor_unit** | **Dict[str, object]** |  | [optional] 
**format** | [**MicrosoftGraphWorkbookChartAxisFormat**](MicrosoftGraphWorkbookChartAxisFormat.md) |  | [optional] 
**major_gridlines** | [**MicrosoftGraphWorkbookChartGridlines**](MicrosoftGraphWorkbookChartGridlines.md) |  | [optional] 
**minor_gridlines** | [**MicrosoftGraphWorkbookChartGridlines**](MicrosoftGraphWorkbookChartGridlines.md) |  | [optional] 
**title** | [**MicrosoftGraphWorkbookChartAxisTitle**](MicrosoftGraphWorkbookChartAxisTitle.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_workbook_chart_axis import MicrosoftGraphWorkbookChartAxis

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphWorkbookChartAxis from a JSON string
microsoft_graph_workbook_chart_axis_instance = MicrosoftGraphWorkbookChartAxis.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphWorkbookChartAxis.to_json())

# convert the object into a dict
microsoft_graph_workbook_chart_axis_dict = microsoft_graph_workbook_chart_axis_instance.to_dict()
# create an instance of MicrosoftGraphWorkbookChartAxis from a dict
microsoft_graph_workbook_chart_axis_from_dict = MicrosoftGraphWorkbookChartAxis.from_dict(microsoft_graph_workbook_chart_axis_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


