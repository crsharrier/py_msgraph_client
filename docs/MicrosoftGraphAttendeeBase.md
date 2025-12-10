# MicrosoftGraphAttendeeBase


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**email_address** | [**MicrosoftGraphEmailAddress**](MicrosoftGraphEmailAddress.md) |  | [optional] 
**type** | [**MicrosoftGraphAttendeeType**](MicrosoftGraphAttendeeType.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_attendee_base import MicrosoftGraphAttendeeBase

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphAttendeeBase from a JSON string
microsoft_graph_attendee_base_instance = MicrosoftGraphAttendeeBase.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphAttendeeBase.to_json())

# convert the object into a dict
microsoft_graph_attendee_base_dict = microsoft_graph_attendee_base_instance.to_dict()
# create an instance of MicrosoftGraphAttendeeBase from a dict
microsoft_graph_attendee_base_from_dict = MicrosoftGraphAttendeeBase.from_dict(microsoft_graph_attendee_base_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


