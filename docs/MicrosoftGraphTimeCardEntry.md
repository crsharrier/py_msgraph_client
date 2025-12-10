# MicrosoftGraphTimeCardEntry


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**breaks** | [**List[MicrosoftGraphTimeCardBreak]**](MicrosoftGraphTimeCardBreak.md) | The clock-in event of the timeCard. | [optional] 
**clock_in_event** | [**MicrosoftGraphTimeCardEvent**](MicrosoftGraphTimeCardEvent.md) |  | [optional] 
**clock_out_event** | [**MicrosoftGraphTimeCardEvent**](MicrosoftGraphTimeCardEvent.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_time_card_entry import MicrosoftGraphTimeCardEntry

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphTimeCardEntry from a JSON string
microsoft_graph_time_card_entry_instance = MicrosoftGraphTimeCardEntry.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphTimeCardEntry.to_json())

# convert the object into a dict
microsoft_graph_time_card_entry_dict = microsoft_graph_time_card_entry_instance.to_dict()
# create an instance of MicrosoftGraphTimeCardEntry from a dict
microsoft_graph_time_card_entry_from_dict = MicrosoftGraphTimeCardEntry.from_dict(microsoft_graph_time_card_entry_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


