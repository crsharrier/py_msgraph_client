# MicrosoftGraphWorkbookChartSeries


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**name** | **str** | The name of a series in a chart. | [optional] 
**format** | [**MicrosoftGraphWorkbookChartSeriesFormat**](MicrosoftGraphWorkbookChartSeriesFormat.md) |  | [optional] 
**points** | [**List[MicrosoftGraphWorkbookChartPoint]**](MicrosoftGraphWorkbookChartPoint.md) | A collection of all points in the series. Read-only. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_workbook_chart_series import MicrosoftGraphWorkbookChartSeries

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphWorkbookChartSeries from a JSON string
microsoft_graph_workbook_chart_series_instance = MicrosoftGraphWorkbookChartSeries.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphWorkbookChartSeries.to_json())

# convert the object into a dict
microsoft_graph_workbook_chart_series_dict = microsoft_graph_workbook_chart_series_instance.to_dict()
# create an instance of MicrosoftGraphWorkbookChartSeries from a dict
microsoft_graph_workbook_chart_series_from_dict = MicrosoftGraphWorkbookChartSeries.from_dict(microsoft_graph_workbook_chart_series_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


