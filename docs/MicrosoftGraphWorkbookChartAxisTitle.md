# MicrosoftGraphWorkbookChartAxisTitle


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**text** | **str** | Represents the axis title. | [optional] 
**visible** | **bool** | A Boolean that specifies the visibility of an axis title. | [optional] 
**format** | [**MicrosoftGraphWorkbookChartAxisTitleFormat**](MicrosoftGraphWorkbookChartAxisTitleFormat.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_workbook_chart_axis_title import MicrosoftGraphWorkbookChartAxisTitle

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphWorkbookChartAxisTitle from a JSON string
microsoft_graph_workbook_chart_axis_title_instance = MicrosoftGraphWorkbookChartAxisTitle.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphWorkbookChartAxisTitle.to_json())

# convert the object into a dict
microsoft_graph_workbook_chart_axis_title_dict = microsoft_graph_workbook_chart_axis_title_instance.to_dict()
# create an instance of MicrosoftGraphWorkbookChartAxisTitle from a dict
microsoft_graph_workbook_chart_axis_title_from_dict = MicrosoftGraphWorkbookChartAxisTitle.from_dict(microsoft_graph_workbook_chart_axis_title_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


