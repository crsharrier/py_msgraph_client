# MicrosoftGraphWorkbookApplication


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**calculation_mode** | **str** | Returns the calculation mode used in the workbook. Possible values are: Automatic, AutomaticExceptTables, Manual. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_workbook_application import MicrosoftGraphWorkbookApplication

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphWorkbookApplication from a JSON string
microsoft_graph_workbook_application_instance = MicrosoftGraphWorkbookApplication.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphWorkbookApplication.to_json())

# convert the object into a dict
microsoft_graph_workbook_application_dict = microsoft_graph_workbook_application_instance.to_dict()
# create an instance of MicrosoftGraphWorkbookApplication from a dict
microsoft_graph_workbook_application_from_dict = MicrosoftGraphWorkbookApplication.from_dict(microsoft_graph_workbook_application_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


