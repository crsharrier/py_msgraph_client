# MicrosoftGraphPrinterDefaults


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**color_mode** | [**MicrosoftGraphPrintColorMode**](MicrosoftGraphPrintColorMode.md) |  | [optional] 
**content_type** | **str** | The default content (MIME) type to use when processing documents. | [optional] 
**copies_per_job** | **float** | The default number of copies printed per job. | [optional] 
**dpi** | **float** | The default resolution in DPI to use when printing the job. | [optional] 
**duplex_mode** | [**MicrosoftGraphPrintDuplexMode**](MicrosoftGraphPrintDuplexMode.md) |  | [optional] 
**finishings** | [**List[MicrosoftGraphPrintFinishing]**](MicrosoftGraphPrintFinishing.md) | The default set of finishings to apply to print jobs. Valid values are described in the following table. | [optional] 
**fit_pdf_to_page** | **bool** | The default fitPdfToPage setting. True to fit each page of a PDF document to a physical sheet of media; false to let the printer decide how to lay out impressions. | [optional] 
**input_bin** | **str** | The default input bin that serves as the paper source. | [optional] 
**media_color** | **str** | The default media (such as paper) color to print the document on. | [optional] 
**media_size** | **str** | The default media size to use. Supports standard size names for ISO and ANSI media sizes. Valid values are listed in the printerCapabilities topic. | [optional] 
**media_type** | **str** | The default media (such as paper) type to print the document on. | [optional] 
**multipage_layout** | [**MicrosoftGraphPrintMultipageLayout**](MicrosoftGraphPrintMultipageLayout.md) |  | [optional] 
**orientation** | [**MicrosoftGraphPrintOrientation**](MicrosoftGraphPrintOrientation.md) |  | [optional] 
**output_bin** | **str** | The default output bin to place completed prints into. See the printer&#39;s capabilities for a list of supported output bins. | [optional] 
**pages_per_sheet** | **float** | The default number of document pages to print on each sheet. | [optional] 
**quality** | [**MicrosoftGraphPrintQuality**](MicrosoftGraphPrintQuality.md) |  | [optional] 
**scaling** | [**MicrosoftGraphPrintScaling**](MicrosoftGraphPrintScaling.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_printer_defaults import MicrosoftGraphPrinterDefaults

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphPrinterDefaults from a JSON string
microsoft_graph_printer_defaults_instance = MicrosoftGraphPrinterDefaults.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphPrinterDefaults.to_json())

# convert the object into a dict
microsoft_graph_printer_defaults_dict = microsoft_graph_printer_defaults_instance.to_dict()
# create an instance of MicrosoftGraphPrinterDefaults from a dict
microsoft_graph_printer_defaults_from_dict = MicrosoftGraphPrinterDefaults.from_dict(microsoft_graph_printer_defaults_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


