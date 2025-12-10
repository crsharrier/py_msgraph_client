# MicrosoftGraphCalendar


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**allowed_online_meeting_providers** | [**List[MicrosoftGraphOnlineMeetingProviderType]**](MicrosoftGraphOnlineMeetingProviderType.md) | Represent the online meeting service providers that can be used to create online meetings in this calendar. Possible values are: unknown, skypeForBusiness, skypeForConsumer, teamsForBusiness. | [optional] 
**can_edit** | **bool** | true if the user can write to the calendar, false otherwise. This property is true for the user who created the calendar. This property is also true for a user who shared a calendar and granted write access. | [optional] 
**can_share** | **bool** | true if the user has permission to share the calendar, false otherwise. Only the user who created the calendar can share it. | [optional] 
**can_view_private_items** | **bool** | If true, the user can read calendar items that have been marked private, false otherwise. | [optional] 
**change_key** | **str** | Identifies the version of the calendar object. Every time the calendar is changed, changeKey changes as well. This allows Exchange to apply changes to the correct version of the object. Read-only. | [optional] 
**color** | [**MicrosoftGraphCalendarColor**](MicrosoftGraphCalendarColor.md) |  | [optional] 
**default_online_meeting_provider** | [**MicrosoftGraphOnlineMeetingProviderType**](MicrosoftGraphOnlineMeetingProviderType.md) |  | [optional] 
**hex_color** | **str** | The calendar color, expressed in a hex color code of three hexadecimal values, each ranging from 00 to FF and representing the red, green, or blue components of the color in the RGB color space. If the user has never explicitly set a color for the calendar, this property is empty. Read-only. | [optional] 
**is_default_calendar** | **bool** | true if this is the default calendar where new events are created by default, false otherwise. | [optional] 
**is_removable** | **bool** | Indicates whether this user calendar can be deleted from the user mailbox. | [optional] 
**is_tallying_responses** | **bool** | Indicates whether this user calendar supports tracking of meeting responses. Only meeting invites sent from users&#39; primary calendars support tracking of meeting responses. | [optional] 
**name** | **str** | The calendar name. | [optional] 
**owner** | [**MicrosoftGraphEmailAddress**](MicrosoftGraphEmailAddress.md) |  | [optional] 
**calendar_permissions** | [**List[MicrosoftGraphCalendarPermission]**](MicrosoftGraphCalendarPermission.md) | The permissions of the users with whom the calendar is shared. | [optional] 
**calendar_view** | [**List[MicrosoftGraphEvent]**](MicrosoftGraphEvent.md) | The calendar view for the calendar. Navigation property. Read-only. | [optional] 
**events** | [**List[MicrosoftGraphEvent]**](MicrosoftGraphEvent.md) | The events in the calendar. Navigation property. Read-only. | [optional] 
**multi_value_extended_properties** | [**List[MicrosoftGraphMultiValueLegacyExtendedProperty]**](MicrosoftGraphMultiValueLegacyExtendedProperty.md) | The collection of multi-value extended properties defined for the calendar. Read-only. Nullable. | [optional] 
**single_value_extended_properties** | [**List[MicrosoftGraphSingleValueLegacyExtendedProperty]**](MicrosoftGraphSingleValueLegacyExtendedProperty.md) | The collection of single-value extended properties defined for the calendar. Read-only. Nullable. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_calendar import MicrosoftGraphCalendar

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphCalendar from a JSON string
microsoft_graph_calendar_instance = MicrosoftGraphCalendar.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphCalendar.to_json())

# convert the object into a dict
microsoft_graph_calendar_dict = microsoft_graph_calendar_instance.to_dict()
# create an instance of MicrosoftGraphCalendar from a dict
microsoft_graph_calendar_from_dict = MicrosoftGraphCalendar.from_dict(microsoft_graph_calendar_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


