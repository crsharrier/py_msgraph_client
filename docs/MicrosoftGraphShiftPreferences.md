# MicrosoftGraphShiftPreferences


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**created_by** | [**MicrosoftGraphIdentitySet**](MicrosoftGraphIdentitySet.md) |  | [optional] 
**created_date_time** | **datetime** | The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z | [optional] [readonly] 
**last_modified_by** | [**MicrosoftGraphIdentitySet**](MicrosoftGraphIdentitySet.md) |  | [optional] 
**last_modified_date_time** | **datetime** | The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z | [optional] [readonly] 
**availability** | [**List[MicrosoftGraphShiftAvailability]**](MicrosoftGraphShiftAvailability.md) | Availability of the user to be scheduled for work and its recurrence pattern. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_shift_preferences import MicrosoftGraphShiftPreferences

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphShiftPreferences from a JSON string
microsoft_graph_shift_preferences_instance = MicrosoftGraphShiftPreferences.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphShiftPreferences.to_json())

# convert the object into a dict
microsoft_graph_shift_preferences_dict = microsoft_graph_shift_preferences_instance.to_dict()
# create an instance of MicrosoftGraphShiftPreferences from a dict
microsoft_graph_shift_preferences_from_dict = MicrosoftGraphShiftPreferences.from_dict(microsoft_graph_shift_preferences_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


