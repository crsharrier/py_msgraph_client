# MicrosoftGraphPrinterCapabilities


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bottom_margins** | **List[Optional[float]]** | A list of supported bottom margins(in microns) for the printer. | [optional] 
**collation** | **bool** | True if the printer supports collating when printing muliple copies of a multi-page document; false otherwise. | [optional] 
**color_modes** | [**List[MicrosoftGraphPrintColorMode]**](MicrosoftGraphPrintColorMode.md) | The color modes supported by the printer. Valid values are described in the following table. | [optional] 
**content_types** | **List[Optional[str]]** | A list of supported content (MIME) types that the printer supports. It is not guaranteed that the Universal Print service supports printing all of these MIME types. | [optional] 
**copies_per_job** | [**MicrosoftGraphIntegerRange**](MicrosoftGraphIntegerRange.md) |  | [optional] 
**dpis** | **List[Optional[float]]** | The list of print resolutions in DPI that are supported by the printer. | [optional] 
**duplex_modes** | [**List[MicrosoftGraphPrintDuplexMode]**](MicrosoftGraphPrintDuplexMode.md) | The list of duplex modes that are supported by the printer. Valid values are described in the following table. | [optional] 
**feed_orientations** | [**List[MicrosoftGraphPrinterFeedOrientation]**](MicrosoftGraphPrinterFeedOrientation.md) | The list of feed orientations that are supported by the printer. | [optional] 
**finishings** | [**List[MicrosoftGraphPrintFinishing]**](MicrosoftGraphPrintFinishing.md) | Finishing processes the printer supports for a printed document. | [optional] 
**input_bins** | **List[Optional[str]]** | Supported input bins for the printer. | [optional] 
**is_color_printing_supported** | **bool** | True if color printing is supported by the printer; false otherwise. Read-only. | [optional] 
**is_page_range_supported** | **bool** | True if the printer supports printing by page ranges; false otherwise. | [optional] 
**left_margins** | **List[Optional[float]]** | A list of supported left margins(in microns) for the printer. | [optional] 
**media_colors** | **List[Optional[str]]** | The media (i.e., paper) colors supported by the printer. | [optional] 
**media_sizes** | **List[Optional[str]]** | The media sizes supported by the printer. Supports standard size names for ISO and ANSI media sizes. Valid values are in the following table. | [optional] 
**media_types** | **List[Optional[str]]** | The media types supported by the printer. | [optional] 
**multipage_layouts** | [**List[MicrosoftGraphPrintMultipageLayout]**](MicrosoftGraphPrintMultipageLayout.md) | The presentation directions supported by the printer. Supported values are described in the following table. | [optional] 
**orientations** | [**List[MicrosoftGraphPrintOrientation]**](MicrosoftGraphPrintOrientation.md) | The print orientations supported by the printer. Valid values are described in the following table. | [optional] 
**output_bins** | **List[Optional[str]]** | The printer&#39;s supported output bins (trays). | [optional] 
**pages_per_sheet** | **List[Optional[float]]** | Supported number of Input Pages to impose upon a single Impression. | [optional] 
**qualities** | [**List[MicrosoftGraphPrintQuality]**](MicrosoftGraphPrintQuality.md) | The print qualities supported by the printer. | [optional] 
**right_margins** | **List[Optional[float]]** | A list of supported right margins(in microns) for the printer. | [optional] 
**scalings** | [**List[MicrosoftGraphPrintScaling]**](MicrosoftGraphPrintScaling.md) | Supported print scalings. | [optional] 
**supports_fit_pdf_to_page** | **bool** | True if the printer supports scaling PDF pages to match the print media size; false otherwise. | [optional] 
**top_margins** | **List[Optional[float]]** | A list of supported top margins(in microns) for the printer. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_printer_capabilities import MicrosoftGraphPrinterCapabilities

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphPrinterCapabilities from a JSON string
microsoft_graph_printer_capabilities_instance = MicrosoftGraphPrinterCapabilities.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphPrinterCapabilities.to_json())

# convert the object into a dict
microsoft_graph_printer_capabilities_dict = microsoft_graph_printer_capabilities_instance.to_dict()
# create an instance of MicrosoftGraphPrinterCapabilities from a dict
microsoft_graph_printer_capabilities_from_dict = MicrosoftGraphPrinterCapabilities.from_dict(microsoft_graph_printer_capabilities_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


