# MicrosoftGraphWorkbookChartDataLabels


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**position** | **str** | DataLabelPosition value that represents the position of the data label. The possible values are: None, Center, InsideEnd, InsideBase, OutsideEnd, Left, Right, Top, Bottom, BestFit, Callout. | [optional] 
**separator** | **str** | String that represents the separator used for the data labels on a chart. | [optional] 
**show_bubble_size** | **bool** | Boolean value that represents whether the data label bubble size is visible. | [optional] 
**show_category_name** | **bool** | Boolean value that represents whether the data label category name is visible. | [optional] 
**show_legend_key** | **bool** | Boolean value that represents whether the data label legend key is visible. | [optional] 
**show_percentage** | **bool** | Boolean value that represents whether the data label percentage is visible. | [optional] 
**show_series_name** | **bool** | Boolean value that represents whether the data label series name is visible. | [optional] 
**show_value** | **bool** | Boolean value that represents whether the data label value is visible. | [optional] 
**format** | [**MicrosoftGraphWorkbookChartDataLabelFormat**](MicrosoftGraphWorkbookChartDataLabelFormat.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_workbook_chart_data_labels import MicrosoftGraphWorkbookChartDataLabels

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphWorkbookChartDataLabels from a JSON string
microsoft_graph_workbook_chart_data_labels_instance = MicrosoftGraphWorkbookChartDataLabels.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphWorkbookChartDataLabels.to_json())

# convert the object into a dict
microsoft_graph_workbook_chart_data_labels_dict = microsoft_graph_workbook_chart_data_labels_instance.to_dict()
# create an instance of MicrosoftGraphWorkbookChartDataLabels from a dict
microsoft_graph_workbook_chart_data_labels_from_dict = MicrosoftGraphWorkbookChartDataLabels.from_dict(microsoft_graph_workbook_chart_data_labels_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


