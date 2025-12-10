# MicrosoftGraphAttendee


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**email_address** | [**MicrosoftGraphEmailAddress**](MicrosoftGraphEmailAddress.md) |  | [optional] 
**type** | [**MicrosoftGraphAttendeeType**](MicrosoftGraphAttendeeType.md) |  | [optional] 
**proposed_new_time** | [**MicrosoftGraphTimeSlot**](MicrosoftGraphTimeSlot.md) |  | [optional] 
**status** | [**MicrosoftGraphResponseStatus**](MicrosoftGraphResponseStatus.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_attendee import MicrosoftGraphAttendee

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphAttendee from a JSON string
microsoft_graph_attendee_instance = MicrosoftGraphAttendee.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphAttendee.to_json())

# convert the object into a dict
microsoft_graph_attendee_dict = microsoft_graph_attendee_instance.to_dict()
# create an instance of MicrosoftGraphAttendee from a dict
microsoft_graph_attendee_from_dict = MicrosoftGraphAttendee.from_dict(microsoft_graph_attendee_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


