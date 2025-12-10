# MicrosoftGraphWorkbookChartFont


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**bold** | **bool** | Indicates whether the fond is bold. | [optional] 
**color** | **str** | The HTML color code representation of the text color. For example #FF0000 represents Red. | [optional] 
**italic** | **bool** | Indicates whether the fond is italic. | [optional] 
**name** | **str** | The font name. For example &#39;Calibri&#39;. | [optional] 
**size** | **float** | The size of the font. For example,  11. | [optional] 
**underline** | **str** | The type of underlining applied to the font. The possible values are: None, Single. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_workbook_chart_font import MicrosoftGraphWorkbookChartFont

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphWorkbookChartFont from a JSON string
microsoft_graph_workbook_chart_font_instance = MicrosoftGraphWorkbookChartFont.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphWorkbookChartFont.to_json())

# convert the object into a dict
microsoft_graph_workbook_chart_font_dict = microsoft_graph_workbook_chart_font_instance.to_dict()
# create an instance of MicrosoftGraphWorkbookChartFont from a dict
microsoft_graph_workbook_chart_font_from_dict = MicrosoftGraphWorkbookChartFont.from_dict(microsoft_graph_workbook_chart_font_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


