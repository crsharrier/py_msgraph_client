# MicrosoftGraphSchedule


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**enabled** | **bool** | Indicates whether the schedule is enabled for the team. Required. | [optional] 
**is_activities_included_when_copying_shifts_enabled** | **bool** | Indicates whether copied shifts include activities from the original shift. | [optional] 
**offer_shift_requests_enabled** | **bool** | Indicates whether offer shift requests are enabled for the schedule. | [optional] 
**open_shifts_enabled** | **bool** | Indicates whether open shifts are enabled for the schedule. | [optional] 
**provision_status** | [**MicrosoftGraphOperationStatus**](MicrosoftGraphOperationStatus.md) |  | [optional] 
**provision_status_code** | **str** | Additional information about why schedule provisioning failed. | [optional] [readonly] 
**start_day_of_week** | [**MicrosoftGraphDayOfWeek**](MicrosoftGraphDayOfWeek.md) |  | [optional] 
**swap_shifts_requests_enabled** | **bool** | Indicates whether swap shifts requests are enabled for the schedule. | [optional] 
**time_clock_enabled** | **bool** | Indicates whether time clock is enabled for the schedule. | [optional] 
**time_clock_settings** | [**MicrosoftGraphTimeClockSettings**](MicrosoftGraphTimeClockSettings.md) |  | [optional] 
**time_off_requests_enabled** | **bool** | Indicates whether time off requests are enabled for the schedule. | [optional] 
**time_zone** | **str** | Indicates the time zone of the schedule team using tz database format. Required. | [optional] 
**workforce_integration_ids** | **List[Optional[str]]** | The IDs for the workforce integrations associated with this schedule. | [optional] 
**day_notes** | [**List[MicrosoftGraphDayNote]**](MicrosoftGraphDayNote.md) | The day notes in the schedule. | [optional] 
**offer_shift_requests** | [**List[MicrosoftGraphOfferShiftRequest]**](MicrosoftGraphOfferShiftRequest.md) | The offer requests for shifts in the schedule. | [optional] 
**open_shift_change_requests** | [**List[MicrosoftGraphOpenShiftChangeRequest]**](MicrosoftGraphOpenShiftChangeRequest.md) | The open shift requests in the schedule. | [optional] 
**open_shifts** | [**List[MicrosoftGraphOpenShift]**](MicrosoftGraphOpenShift.md) | The set of open shifts in a scheduling group in the schedule. | [optional] 
**scheduling_groups** | [**List[MicrosoftGraphSchedulingGroup]**](MicrosoftGraphSchedulingGroup.md) | The logical grouping of users in the schedule (usually by role). | [optional] 
**shifts** | [**List[MicrosoftGraphShift]**](MicrosoftGraphShift.md) | The shifts in the schedule. | [optional] 
**swap_shifts_change_requests** | [**List[MicrosoftGraphSwapShiftsChangeRequest]**](MicrosoftGraphSwapShiftsChangeRequest.md) | The swap requests for shifts in the schedule. | [optional] 
**time_cards** | [**List[MicrosoftGraphTimeCard]**](MicrosoftGraphTimeCard.md) | The time cards in the schedule. | [optional] 
**time_off_reasons** | [**List[MicrosoftGraphTimeOffReason]**](MicrosoftGraphTimeOffReason.md) | The set of reasons for a time off in the schedule. | [optional] 
**time_off_requests** | [**List[MicrosoftGraphTimeOffRequest]**](MicrosoftGraphTimeOffRequest.md) | The time off requests in the schedule. | [optional] 
**times_off** | [**List[MicrosoftGraphTimeOff]**](MicrosoftGraphTimeOff.md) | The instances of times off in the schedule. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_schedule import MicrosoftGraphSchedule

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphSchedule from a JSON string
microsoft_graph_schedule_instance = MicrosoftGraphSchedule.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphSchedule.to_json())

# convert the object into a dict
microsoft_graph_schedule_dict = microsoft_graph_schedule_instance.to_dict()
# create an instance of MicrosoftGraphSchedule from a dict
microsoft_graph_schedule_from_dict = MicrosoftGraphSchedule.from_dict(microsoft_graph_schedule_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


