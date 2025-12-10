# MicrosoftGraphPrinter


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
**has_physical_device** | **bool** | True if the printer has a physical device for printing. Read-only. | [optional] 
**is_shared** | **bool** | True if the printer is shared; false otherwise. Read-only. | [optional] 
**last_seen_date_time** | **datetime** | The most recent dateTimeOffset when a printer interacted with Universal Print. Read-only. | [optional] 
**registered_date_time** | **datetime** | The DateTimeOffset when the printer was registered. Read-only. | [optional] 
**connectors** | [**List[MicrosoftGraphPrintConnector]**](MicrosoftGraphPrintConnector.md) | The connectors that are associated with the printer. | [optional] 
**shares** | [**List[MicrosoftGraphPrinterShare]**](MicrosoftGraphPrinterShare.md) | The list of printerShares that are associated with the printer. Currently, only one printerShare can be associated with the printer. Read-only. Nullable. | [optional] 
**task_triggers** | [**List[MicrosoftGraphPrintTaskTrigger]**](MicrosoftGraphPrintTaskTrigger.md) | A list of task triggers that are associated with the printer. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_printer import MicrosoftGraphPrinter

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphPrinter from a JSON string
microsoft_graph_printer_instance = MicrosoftGraphPrinter.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphPrinter.to_json())

# convert the object into a dict
microsoft_graph_printer_dict = microsoft_graph_printer_instance.to_dict()
# create an instance of MicrosoftGraphPrinter from a dict
microsoft_graph_printer_from_dict = MicrosoftGraphPrinter.from_dict(microsoft_graph_printer_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


