# MicrosoftGraphWorkbookChartTitle


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**overlay** | **bool** | Indicates whether the chart title will overlay the chart or not. | [optional] 
**text** | **str** | The title text of the chart. | [optional] 
**visible** | **bool** | Indicates whether the chart title is visible. | [optional] 
**format** | [**MicrosoftGraphWorkbookChartTitleFormat**](MicrosoftGraphWorkbookChartTitleFormat.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_workbook_chart_title import MicrosoftGraphWorkbookChartTitle

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphWorkbookChartTitle from a JSON string
microsoft_graph_workbook_chart_title_instance = MicrosoftGraphWorkbookChartTitle.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphWorkbookChartTitle.to_json())

# convert the object into a dict
microsoft_graph_workbook_chart_title_dict = microsoft_graph_workbook_chart_title_instance.to_dict()
# create an instance of MicrosoftGraphWorkbookChartTitle from a dict
microsoft_graph_workbook_chart_title_from_dict = MicrosoftGraphWorkbookChartTitle.from_dict(microsoft_graph_workbook_chart_title_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


