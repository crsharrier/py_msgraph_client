# MicrosoftGraphWorkbookChartPoint


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**value** | **Dict[str, object]** |  | [optional] 
**format** | [**MicrosoftGraphWorkbookChartPointFormat**](MicrosoftGraphWorkbookChartPointFormat.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_workbook_chart_point import MicrosoftGraphWorkbookChartPoint

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphWorkbookChartPoint from a JSON string
microsoft_graph_workbook_chart_point_instance = MicrosoftGraphWorkbookChartPoint.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphWorkbookChartPoint.to_json())

# convert the object into a dict
microsoft_graph_workbook_chart_point_dict = microsoft_graph_workbook_chart_point_instance.to_dict()
# create an instance of MicrosoftGraphWorkbookChartPoint from a dict
microsoft_graph_workbook_chart_point_from_dict = MicrosoftGraphWorkbookChartPoint.from_dict(microsoft_graph_workbook_chart_point_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


