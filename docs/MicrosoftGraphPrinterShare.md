# MicrosoftGraphPrinterShare


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**capabilities** | [**MicrosoftGraphPrinterCapabilities**](MicrosoftGraphPrinterCapabilities.md) |  | [optional] 
**defaults** | [**MicrosoftGraphPrinterDefaults**](MicrosoftGraphPrinterDefaults.md) |  | [optional] 
**display_name** | **str** | The name of the printer/printerShare. | [optional] 
**is_accepting_jobs** | **bool** | Specifies whether the printer/printerShare is currently accepting new print jobs. | [optional] 
**location** | [**MicrosoftGraphPrinterLocation**](MicrosoftGraphPrinterLocation.md) |  | [optional] 
**manufacturer** | **str** | The manufacturer of the printer/printerShare. | [optional] 
**model** | **str** | The model name of the printer/printerShare. | [optional] 
**status** | [**MicrosoftGraphPrinterStatus**](MicrosoftGraphPrinterStatus.md) |  | [optional] 
**jobs** | [**List[MicrosoftGraphPrintJob]**](MicrosoftGraphPrintJob.md) | The list of jobs that are queued for printing by the printer/printerShare. | [optional] 
**allow_all_users** | **bool** | If true, all users and groups will be granted access to this printer share. This supersedes the allow lists defined by the allowedUsers and allowedGroups navigation properties. | [optional] 
**created_date_time** | **datetime** | The DateTimeOffset when the printer share was created. Read-only. | [optional] 
**view_point** | [**MicrosoftGraphPrinterShareViewpoint**](MicrosoftGraphPrinterShareViewpoint.md) |  | [optional] 
**allowed_groups** | [**List[MicrosoftGraphGroup]**](MicrosoftGraphGroup.md) | The groups whose users have access to print using the printer. | [optional] 
**allowed_users** | [**List[MicrosoftGraphUser]**](MicrosoftGraphUser.md) | The users who have access to print using the printer. | [optional] 
**printer** | [**MicrosoftGraphPrinter**](MicrosoftGraphPrinter.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_printer_share import MicrosoftGraphPrinterShare

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphPrinterShare from a JSON string
microsoft_graph_printer_share_instance = MicrosoftGraphPrinterShare.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphPrinterShare.to_json())

# convert the object into a dict
microsoft_graph_printer_share_dict = microsoft_graph_printer_share_instance.to_dict()
# create an instance of MicrosoftGraphPrinterShare from a dict
microsoft_graph_printer_share_from_dict = MicrosoftGraphPrinterShare.from_dict(microsoft_graph_printer_share_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


