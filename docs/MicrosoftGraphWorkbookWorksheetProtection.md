# MicrosoftGraphWorkbookWorksheetProtection


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**options** | [**MicrosoftGraphWorkbookWorksheetProtectionOptions**](MicrosoftGraphWorkbookWorksheetProtectionOptions.md) |  | [optional] 
**protected** | **bool** | Indicates whether the worksheet is protected.  Read-only. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_workbook_worksheet_protection import MicrosoftGraphWorkbookWorksheetProtection

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphWorkbookWorksheetProtection from a JSON string
microsoft_graph_workbook_worksheet_protection_instance = MicrosoftGraphWorkbookWorksheetProtection.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphWorkbookWorksheetProtection.to_json())

# convert the object into a dict
microsoft_graph_workbook_worksheet_protection_dict = microsoft_graph_workbook_worksheet_protection_instance.to_dict()
# create an instance of MicrosoftGraphWorkbookWorksheetProtection from a dict
microsoft_graph_workbook_worksheet_protection_from_dict = MicrosoftGraphWorkbookWorksheetProtection.from_dict(microsoft_graph_workbook_worksheet_protection_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


