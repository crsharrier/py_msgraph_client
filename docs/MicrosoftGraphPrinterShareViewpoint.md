# MicrosoftGraphPrinterShareViewpoint


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**last_used_date_time** | **datetime** | Date and time when the printer was last used by the signed-in user. The timestamp type represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_printer_share_viewpoint import MicrosoftGraphPrinterShareViewpoint

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphPrinterShareViewpoint from a JSON string
microsoft_graph_printer_share_viewpoint_instance = MicrosoftGraphPrinterShareViewpoint.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphPrinterShareViewpoint.to_json())

# convert the object into a dict
microsoft_graph_printer_share_viewpoint_dict = microsoft_graph_printer_share_viewpoint_instance.to_dict()
# create an instance of MicrosoftGraphPrinterShareViewpoint from a dict
microsoft_graph_printer_share_viewpoint_from_dict = MicrosoftGraphPrinterShareViewpoint.from_dict(microsoft_graph_printer_share_viewpoint_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


