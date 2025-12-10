# MicrosoftGraphOpenShift


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**created_by** | [**MicrosoftGraphIdentitySet**](MicrosoftGraphIdentitySet.md) |  | [optional] 
**created_date_time** | **datetime** | The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z | [optional] [readonly] 
**last_modified_by** | [**MicrosoftGraphIdentitySet**](MicrosoftGraphIdentitySet.md) |  | [optional] 
**last_modified_date_time** | **datetime** | The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z | [optional] [readonly] 
**draft_open_shift** | [**MicrosoftGraphOpenShiftItem**](MicrosoftGraphOpenShiftItem.md) |  | [optional] 
**is_staged_for_deletion** | **bool** | The openShift is marked for deletion, a process that is finalized when the schedule is shared. | [optional] 
**scheduling_group_id** | **str** | The ID of the schedulingGroup that contains the openShift. | [optional] 
**shared_open_shift** | [**MicrosoftGraphOpenShiftItem**](MicrosoftGraphOpenShiftItem.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_open_shift import MicrosoftGraphOpenShift

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphOpenShift from a JSON string
microsoft_graph_open_shift_instance = MicrosoftGraphOpenShift.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphOpenShift.to_json())

# convert the object into a dict
microsoft_graph_open_shift_dict = microsoft_graph_open_shift_instance.to_dict()
# create an instance of MicrosoftGraphOpenShift from a dict
microsoft_graph_open_shift_from_dict = MicrosoftGraphOpenShift.from_dict(microsoft_graph_open_shift_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


