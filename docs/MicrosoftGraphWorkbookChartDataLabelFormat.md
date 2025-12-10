# MicrosoftGraphWorkbookChartDataLabelFormat


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**fill** | [**MicrosoftGraphWorkbookChartFill**](MicrosoftGraphWorkbookChartFill.md) |  | [optional] 
**font** | [**MicrosoftGraphWorkbookChartFont**](MicrosoftGraphWorkbookChartFont.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_workbook_chart_data_label_format import MicrosoftGraphWorkbookChartDataLabelFormat

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphWorkbookChartDataLabelFormat from a JSON string
microsoft_graph_workbook_chart_data_label_format_instance = MicrosoftGraphWorkbookChartDataLabelFormat.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphWorkbookChartDataLabelFormat.to_json())

# convert the object into a dict
microsoft_graph_workbook_chart_data_label_format_dict = microsoft_graph_workbook_chart_data_label_format_instance.to_dict()
# create an instance of MicrosoftGraphWorkbookChartDataLabelFormat from a dict
microsoft_graph_workbook_chart_data_label_format_from_dict = MicrosoftGraphWorkbookChartDataLabelFormat.from_dict(microsoft_graph_workbook_chart_data_label_format_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


