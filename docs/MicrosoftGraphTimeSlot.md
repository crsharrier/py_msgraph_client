# MicrosoftGraphTimeSlot


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**end** | [**MicrosoftGraphDateTimeTimeZone**](MicrosoftGraphDateTimeTimeZone.md) |  | [optional] 
**start** | [**MicrosoftGraphDateTimeTimeZone**](MicrosoftGraphDateTimeTimeZone.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_time_slot import MicrosoftGraphTimeSlot

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphTimeSlot from a JSON string
microsoft_graph_time_slot_instance = MicrosoftGraphTimeSlot.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphTimeSlot.to_json())

# convert the object into a dict
microsoft_graph_time_slot_dict = microsoft_graph_time_slot_instance.to_dict()
# create an instance of MicrosoftGraphTimeSlot from a dict
microsoft_graph_time_slot_from_dict = MicrosoftGraphTimeSlot.from_dict(microsoft_graph_time_slot_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


