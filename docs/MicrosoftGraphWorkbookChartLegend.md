# MicrosoftGraphWorkbookChartLegend


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**overlay** | **bool** | Indicates whether the chart legend should overlap with the main body of the chart. | [optional] 
**position** | **str** | Represents the position of the legend on the chart. The possible values are: Top, Bottom, Left, Right, Corner, Custom. | [optional] 
**visible** | **bool** | Indicates whether the chart legend is visible. | [optional] 
**format** | [**MicrosoftGraphWorkbookChartLegendFormat**](MicrosoftGraphWorkbookChartLegendFormat.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_workbook_chart_legend import MicrosoftGraphWorkbookChartLegend

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphWorkbookChartLegend from a JSON string
microsoft_graph_workbook_chart_legend_instance = MicrosoftGraphWorkbookChartLegend.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphWorkbookChartLegend.to_json())

# convert the object into a dict
microsoft_graph_workbook_chart_legend_dict = microsoft_graph_workbook_chart_legend_instance.to_dict()
# create an instance of MicrosoftGraphWorkbookChartLegend from a dict
microsoft_graph_workbook_chart_legend_from_dict = MicrosoftGraphWorkbookChartLegend.from_dict(microsoft_graph_workbook_chart_legend_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


