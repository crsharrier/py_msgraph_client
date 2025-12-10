# MicrosoftGraphSwapShiftsChangeRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**created_by** | [**MicrosoftGraphIdentitySet**](MicrosoftGraphIdentitySet.md) |  | [optional] 
**created_date_time** | **datetime** | The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z | [optional] [readonly] 
**last_modified_by** | [**MicrosoftGraphIdentitySet**](MicrosoftGraphIdentitySet.md) |  | [optional] 
**last_modified_date_time** | **datetime** | The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z | [optional] [readonly] 
**assigned_to** | [**MicrosoftGraphScheduleChangeRequestActor**](MicrosoftGraphScheduleChangeRequestActor.md) |  | [optional] 
**manager_action_date_time** | **datetime** | The date and time when the manager approved or declined the scheduleChangeRequest. The timestamp type represents date and time information using ISO 8601 format and is always in UTC. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z. | [optional] [readonly] 
**manager_action_message** | **str** | The message sent by the manager regarding the scheduleChangeRequest. Optional. | [optional] 
**manager_user_id** | **str** | The user ID of the manager who approved or declined the scheduleChangeRequest. | [optional] [readonly] 
**sender_date_time** | **datetime** | The date and time when the sender sent the scheduleChangeRequest. The timestamp type represents date and time information using ISO 8601 format and is always in UTC. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z. | [optional] [readonly] 
**sender_message** | **str** | The message sent by the sender of the scheduleChangeRequest. Optional. | [optional] 
**sender_user_id** | **str** | The user ID of the sender of the scheduleChangeRequest. | [optional] [readonly] 
**state** | [**MicrosoftGraphScheduleChangeState**](MicrosoftGraphScheduleChangeState.md) |  | [optional] 
**recipient_action_date_time** | **datetime** | The date and time when the recipient approved or declined the request. | [optional] [readonly] 
**recipient_action_message** | **str** | The message sent by the recipient regarding the request. | [optional] 
**recipient_user_id** | **str** | The recipient&#39;s user ID. | [optional] 
**sender_shift_id** | **str** | The sender&#39;s shift ID. | [optional] 
**recipient_shift_id** | **str** | The recipient&#39;s Shift ID | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_swap_shifts_change_request import MicrosoftGraphSwapShiftsChangeRequest

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphSwapShiftsChangeRequest from a JSON string
microsoft_graph_swap_shifts_change_request_instance = MicrosoftGraphSwapShiftsChangeRequest.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphSwapShiftsChangeRequest.to_json())

# convert the object into a dict
microsoft_graph_swap_shifts_change_request_dict = microsoft_graph_swap_shifts_change_request_instance.to_dict()
# create an instance of MicrosoftGraphSwapShiftsChangeRequest from a dict
microsoft_graph_swap_shifts_change_request_from_dict = MicrosoftGraphSwapShiftsChangeRequest.from_dict(microsoft_graph_swap_shifts_change_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


