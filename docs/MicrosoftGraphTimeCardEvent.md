# MicrosoftGraphTimeCardEvent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date_time** | **datetime** | The time the entry is recorded. | [optional] 
**is_at_approved_location** | **bool** | Indicates whether this action happens at an approved location. | [optional] 
**notes** | [**MicrosoftGraphItemBody**](MicrosoftGraphItemBody.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_time_card_event import MicrosoftGraphTimeCardEvent

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphTimeCardEvent from a JSON string
microsoft_graph_time_card_event_instance = MicrosoftGraphTimeCardEvent.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphTimeCardEvent.to_json())

# convert the object into a dict
microsoft_graph_time_card_event_dict = microsoft_graph_time_card_event_instance.to_dict()
# create an instance of MicrosoftGraphTimeCardEvent from a dict
microsoft_graph_time_card_event_from_dict = MicrosoftGraphTimeCardEvent.from_dict(microsoft_graph_time_card_event_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


