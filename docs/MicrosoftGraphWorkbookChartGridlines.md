# MicrosoftGraphWorkbookChartGridlines


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**visible** | **bool** | Indicates whether the axis gridlines are visible. | [optional] 
**format** | [**MicrosoftGraphWorkbookChartGridlinesFormat**](MicrosoftGraphWorkbookChartGridlinesFormat.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_workbook_chart_gridlines import MicrosoftGraphWorkbookChartGridlines

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphWorkbookChartGridlines from a JSON string
microsoft_graph_workbook_chart_gridlines_instance = MicrosoftGraphWorkbookChartGridlines.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphWorkbookChartGridlines.to_json())

# convert the object into a dict
microsoft_graph_workbook_chart_gridlines_dict = microsoft_graph_workbook_chart_gridlines_instance.to_dict()
# create an instance of MicrosoftGraphWorkbookChartGridlines from a dict
microsoft_graph_workbook_chart_gridlines_from_dict = MicrosoftGraphWorkbookChartGridlines.from_dict(microsoft_graph_workbook_chart_gridlines_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


