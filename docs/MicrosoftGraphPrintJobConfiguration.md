# MicrosoftGraphPrintJobConfiguration


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**collate** | **bool** | Whether the printer should collate pages wehen printing multiple copies of a multi-page document. | [optional] 
**color_mode** | [**MicrosoftGraphPrintColorMode**](MicrosoftGraphPrintColorMode.md) |  | [optional] 
**copies** | **float** | The number of copies that should be printed. Read-only. | [optional] 
**dpi** | **float** | The resolution to use when printing the job, expressed in dots per inch (DPI). Read-only. | [optional] 
**duplex_mode** | [**MicrosoftGraphPrintDuplexMode**](MicrosoftGraphPrintDuplexMode.md) |  | [optional] 
**feed_orientation** | [**MicrosoftGraphPrinterFeedOrientation**](MicrosoftGraphPrinterFeedOrientation.md) |  | [optional] 
**finishings** | [**List[MicrosoftGraphPrintFinishing]**](MicrosoftGraphPrintFinishing.md) | Finishing processes to use when printing. | [optional] 
**fit_pdf_to_page** | **bool** | True to fit each page of a PDF document to a physical sheet of media; false to let the printer decide how to lay out impressions. | [optional] 
**input_bin** | **str** | The input bin (tray) to use when printing. See the printer&#39;s capabilities for a list of supported input bins. | [optional] 
**margin** | [**MicrosoftGraphPrintMargin**](MicrosoftGraphPrintMargin.md) |  | [optional] 
**media_size** | **str** | The media size to use when printing. Supports standard size names for ISO and ANSI media sizes. Valid values listed in the printerCapabilities topic. | [optional] 
**media_type** | **str** | The default media (such as paper) type to print the document on. | [optional] 
**multipage_layout** | [**MicrosoftGraphPrintMultipageLayout**](MicrosoftGraphPrintMultipageLayout.md) |  | [optional] 
**orientation** | [**MicrosoftGraphPrintOrientation**](MicrosoftGraphPrintOrientation.md) |  | [optional] 
**output_bin** | **str** | The output bin to place completed prints into. See the printer&#39;s capabilities for a list of supported output bins. | [optional] 
**page_ranges** | [**List[MicrosoftGraphIntegerRange]**](MicrosoftGraphIntegerRange.md) | The page ranges to print. Read-only. | [optional] 
**pages_per_sheet** | **float** | The number of document pages to print on each sheet. | [optional] 
**quality** | [**MicrosoftGraphPrintQuality**](MicrosoftGraphPrintQuality.md) |  | [optional] 
**scaling** | [**MicrosoftGraphPrintScaling**](MicrosoftGraphPrintScaling.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_print_job_configuration import MicrosoftGraphPrintJobConfiguration

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphPrintJobConfiguration from a JSON string
microsoft_graph_print_job_configuration_instance = MicrosoftGraphPrintJobConfiguration.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphPrintJobConfiguration.to_json())

# convert the object into a dict
microsoft_graph_print_job_configuration_dict = microsoft_graph_print_job_configuration_instance.to_dict()
# create an instance of MicrosoftGraphPrintJobConfiguration from a dict
microsoft_graph_print_job_configuration_from_dict = MicrosoftGraphPrintJobConfiguration.from_dict(microsoft_graph_print_job_configuration_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


