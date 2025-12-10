# MicrosoftGraphPrinterBase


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

## Example

```python
from msgraph_client.generated.models.microsoft_graph_printer_base import MicrosoftGraphPrinterBase

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphPrinterBase from a JSON string
microsoft_graph_printer_base_instance = MicrosoftGraphPrinterBase.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphPrinterBase.to_json())

# convert the object into a dict
microsoft_graph_printer_base_dict = microsoft_graph_printer_base_instance.to_dict()
# create an instance of MicrosoftGraphPrinterBase from a dict
microsoft_graph_printer_base_from_dict = MicrosoftGraphPrinterBase.from_dict(microsoft_graph_printer_base_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


