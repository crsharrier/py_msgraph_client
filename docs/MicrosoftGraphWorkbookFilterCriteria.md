# MicrosoftGraphWorkbookFilterCriteria


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**color** | **str** | The color applied to the cell. | [optional] 
**criterion1** | **str** | A custom criterion. | [optional] 
**criterion2** | **str** | A custom criterion. | [optional] 
**dynamic_criteria** | **str** | A dynamic formula specified in a custom filter. | [optional] 
**filter_on** | **str** | Indicates whether a filter is applied to a column. | [optional] 
**icon** | [**MicrosoftGraphWorkbookIcon**](MicrosoftGraphWorkbookIcon.md) |  | [optional] 
**operator** | **str** | An operator in a cell; for example, &#x3D;, &gt;, &lt;, &lt;&#x3D;, or &lt;&gt;. | [optional] 
**values** | **Dict[str, object]** |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_workbook_filter_criteria import MicrosoftGraphWorkbookFilterCriteria

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphWorkbookFilterCriteria from a JSON string
microsoft_graph_workbook_filter_criteria_instance = MicrosoftGraphWorkbookFilterCriteria.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphWorkbookFilterCriteria.to_json())

# convert the object into a dict
microsoft_graph_workbook_filter_criteria_dict = microsoft_graph_workbook_filter_criteria_instance.to_dict()
# create an instance of MicrosoftGraphWorkbookFilterCriteria from a dict
microsoft_graph_workbook_filter_criteria_from_dict = MicrosoftGraphWorkbookFilterCriteria.from_dict(microsoft_graph_workbook_filter_criteria_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


