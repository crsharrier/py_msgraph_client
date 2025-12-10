# MicrosoftGraphUserPrint


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**recent_printer_shares** | [**List[MicrosoftGraphPrinterShare]**](MicrosoftGraphPrinterShare.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_user_print import MicrosoftGraphUserPrint

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphUserPrint from a JSON string
microsoft_graph_user_print_instance = MicrosoftGraphUserPrint.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphUserPrint.to_json())

# convert the object into a dict
microsoft_graph_user_print_dict = microsoft_graph_user_print_instance.to_dict()
# create an instance of MicrosoftGraphUserPrint from a dict
microsoft_graph_user_print_from_dict = MicrosoftGraphUserPrint.from_dict(microsoft_graph_user_print_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


