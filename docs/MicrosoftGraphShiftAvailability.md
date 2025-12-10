# MicrosoftGraphShiftAvailability


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**recurrence** | [**MicrosoftGraphPatternedRecurrence**](MicrosoftGraphPatternedRecurrence.md) |  | [optional] 
**time_slots** | [**List[MicrosoftGraphTimeRange]**](MicrosoftGraphTimeRange.md) | The time slot(s) preferred by the user. | [optional] 
**time_zone** | **str** | Specifies the time zone for the indicated time. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_shift_availability import MicrosoftGraphShiftAvailability

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphShiftAvailability from a JSON string
microsoft_graph_shift_availability_instance = MicrosoftGraphShiftAvailability.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphShiftAvailability.to_json())

# convert the object into a dict
microsoft_graph_shift_availability_dict = microsoft_graph_shift_availability_instance.to_dict()
# create an instance of MicrosoftGraphShiftAvailability from a dict
microsoft_graph_shift_availability_from_dict = MicrosoftGraphShiftAvailability.from_dict(microsoft_graph_shift_availability_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


