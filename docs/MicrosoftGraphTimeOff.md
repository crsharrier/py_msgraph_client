# MicrosoftGraphTimeOff


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**created_by** | [**MicrosoftGraphIdentitySet**](MicrosoftGraphIdentitySet.md) |  | [optional] 
**created_date_time** | **datetime** | The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z | [optional] [readonly] 
**last_modified_by** | [**MicrosoftGraphIdentitySet**](MicrosoftGraphIdentitySet.md) |  | [optional] 
**last_modified_date_time** | **datetime** | The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z | [optional] [readonly] 
**draft_time_off** | [**MicrosoftGraphTimeOffItem**](MicrosoftGraphTimeOffItem.md) |  | [optional] 
**is_staged_for_deletion** | **bool** | The timeOff is marked for deletion, a process that is finalized when the schedule is shared. | [optional] 
**shared_time_off** | [**MicrosoftGraphTimeOffItem**](MicrosoftGraphTimeOffItem.md) |  | [optional] 
**user_id** | **str** | ID of the user assigned to the timeOff. Required. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_time_off import MicrosoftGraphTimeOff

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphTimeOff from a JSON string
microsoft_graph_time_off_instance = MicrosoftGraphTimeOff.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphTimeOff.to_json())

# convert the object into a dict
microsoft_graph_time_off_dict = microsoft_graph_time_off_instance.to_dict()
# create an instance of MicrosoftGraphTimeOff from a dict
microsoft_graph_time_off_from_dict = MicrosoftGraphTimeOff.from_dict(microsoft_graph_time_off_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


