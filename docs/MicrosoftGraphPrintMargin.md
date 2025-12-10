# MicrosoftGraphPrintMargin


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bottom** | **float** | The margin in microns from the bottom edge. | [optional] 
**left** | **float** | The margin in microns from the left edge. | [optional] 
**right** | **float** | The margin in microns from the right edge. | [optional] 
**top** | **float** | The margin in microns from the top edge. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_print_margin import MicrosoftGraphPrintMargin

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphPrintMargin from a JSON string
microsoft_graph_print_margin_instance = MicrosoftGraphPrintMargin.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphPrintMargin.to_json())

# convert the object into a dict
microsoft_graph_print_margin_dict = microsoft_graph_print_margin_instance.to_dict()
# create an instance of MicrosoftGraphPrintMargin from a dict
microsoft_graph_print_margin_from_dict = MicrosoftGraphPrintMargin.from_dict(microsoft_graph_print_margin_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


