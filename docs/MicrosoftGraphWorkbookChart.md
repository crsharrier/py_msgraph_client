# MicrosoftGraphWorkbookChart


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**height** | **float** | Represents the height, in points, of the chart object. | [optional] 
**left** | **float** | The distance, in points, from the left side of the chart to the worksheet origin. | [optional] 
**name** | **str** | Represents the name of a chart object. | [optional] 
**top** | **float** | Represents the distance, in points, from the top edge of the object to the top of row 1 (on a worksheet) or the top of the chart area (on a chart). | [optional] 
**width** | **float** | Represents the width, in points, of the chart object. | [optional] 
**axes** | [**MicrosoftGraphWorkbookChartAxes**](MicrosoftGraphWorkbookChartAxes.md) |  | [optional] 
**data_labels** | [**MicrosoftGraphWorkbookChartDataLabels**](MicrosoftGraphWorkbookChartDataLabels.md) |  | [optional] 
**format** | [**MicrosoftGraphWorkbookChartAreaFormat**](MicrosoftGraphWorkbookChartAreaFormat.md) |  | [optional] 
**legend** | [**MicrosoftGraphWorkbookChartLegend**](MicrosoftGraphWorkbookChartLegend.md) |  | [optional] 
**series** | [**List[MicrosoftGraphWorkbookChartSeries]**](MicrosoftGraphWorkbookChartSeries.md) | Represents either a single series or collection of series in the chart. Read-only. | [optional] 
**title** | [**MicrosoftGraphWorkbookChartTitle**](MicrosoftGraphWorkbookChartTitle.md) |  | [optional] 
**worksheet** | [**MicrosoftGraphWorkbookWorksheet**](MicrosoftGraphWorkbookWorksheet.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_workbook_chart import MicrosoftGraphWorkbookChart

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphWorkbookChart from a JSON string
microsoft_graph_workbook_chart_instance = MicrosoftGraphWorkbookChart.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphWorkbookChart.to_json())

# convert the object into a dict
microsoft_graph_workbook_chart_dict = microsoft_graph_workbook_chart_instance.to_dict()
# create an instance of MicrosoftGraphWorkbookChart from a dict
microsoft_graph_workbook_chart_from_dict = MicrosoftGraphWorkbookChart.from_dict(microsoft_graph_workbook_chart_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


