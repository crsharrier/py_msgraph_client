# MicrosoftGraphPrinterStatus


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**description** | **str** | A human-readable description of the printer&#39;s current processing state. Read-only. | [optional] 
**details** | [**List[MicrosoftGraphPrinterProcessingStateDetail]**](MicrosoftGraphPrinterProcessingStateDetail.md) | The list of details describing why the printer is in the current state. Valid values are described in the following table. Read-only. | [optional] 
**state** | [**MicrosoftGraphPrinterProcessingState**](MicrosoftGraphPrinterProcessingState.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_printer_status import MicrosoftGraphPrinterStatus

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphPrinterStatus from a JSON string
microsoft_graph_printer_status_instance = MicrosoftGraphPrinterStatus.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphPrinterStatus.to_json())

# convert the object into a dict
microsoft_graph_printer_status_dict = microsoft_graph_printer_status_instance.to_dict()
# create an instance of MicrosoftGraphPrinterStatus from a dict
microsoft_graph_printer_status_from_dict = MicrosoftGraphPrinterStatus.from_dict(microsoft_graph_printer_status_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


