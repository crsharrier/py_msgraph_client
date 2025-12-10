# MicrosoftGraphTimeCardBreak


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**break_id** | **str** | ID of the timeCardBreak. | [optional] 
**end** | [**MicrosoftGraphTimeCardEvent**](MicrosoftGraphTimeCardEvent.md) |  | [optional] 
**notes** | [**MicrosoftGraphItemBody**](MicrosoftGraphItemBody.md) |  | [optional] 
**start** | [**MicrosoftGraphTimeCardEvent**](MicrosoftGraphTimeCardEvent.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_time_card_break import MicrosoftGraphTimeCardBreak

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphTimeCardBreak from a JSON string
microsoft_graph_time_card_break_instance = MicrosoftGraphTimeCardBreak.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphTimeCardBreak.to_json())

# convert the object into a dict
microsoft_graph_time_card_break_dict = microsoft_graph_time_card_break_instance.to_dict()
# create an instance of MicrosoftGraphTimeCardBreak from a dict
microsoft_graph_time_card_break_from_dict = MicrosoftGraphTimeCardBreak.from_dict(microsoft_graph_time_card_break_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


