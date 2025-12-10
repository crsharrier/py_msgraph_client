# MicrosoftGraphEvent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**categories** | **List[Optional[str]]** | The categories associated with the item | [optional] 
**change_key** | **str** | Identifies the version of the item. Every time the item is changed, changeKey changes as well. This allows Exchange to apply changes to the correct version of the object. Read-only. | [optional] 
**created_date_time** | **datetime** | The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z | [optional] 
**last_modified_date_time** | **datetime** | The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z | [optional] 
**allow_new_time_proposals** | **bool** | true if the meeting organizer allows invitees to propose a new time when responding; otherwise, false. Optional. The default is true. | [optional] 
**attendees** | [**List[MicrosoftGraphAttendee]**](MicrosoftGraphAttendee.md) | The collection of attendees for the event. | [optional] 
**body** | [**MicrosoftGraphItemBody**](MicrosoftGraphItemBody.md) |  | [optional] 
**body_preview** | **str** | The preview of the message associated with the event. It&#39;s in text format. | [optional] 
**cancelled_occurrences** | **List[str]** | Contains occurrenceId property values of canceled instances in a recurring series, if the event is the series master. Instances in a recurring series that are canceled are called canceled occurences.Returned only on $select in a Get operation which specifies the ID (seriesMasterId property value) of a series master event. | [optional] 
**end** | [**MicrosoftGraphDateTimeTimeZone**](MicrosoftGraphDateTimeTimeZone.md) |  | [optional] 
**has_attachments** | **bool** | Set to true if the event has attachments. | [optional] 
**hide_attendees** | **bool** | When set to true, each attendee only sees themselves in the meeting request and meeting Tracking list. The default is false. | [optional] 
**i_cal_uid** | **str** | A unique identifier for an event across calendars. This ID is different for each occurrence in a recurring series. Read-only. | [optional] 
**importance** | [**MicrosoftGraphImportance**](MicrosoftGraphImportance.md) |  | [optional] 
**is_all_day** | **bool** | Set to true if the event lasts all day. If true, regardless of whether it&#39;s a single-day or multi-day event, start, and endtime must be set to midnight and be in the same time zone. | [optional] 
**is_cancelled** | **bool** | Set to true if the event has been canceled. | [optional] 
**is_draft** | **bool** | Set to true if the user has updated the meeting in Outlook but hasn&#39;t sent the updates to attendees. Set to false if all changes are sent, or if the event is an appointment without any attendees. | [optional] 
**is_online_meeting** | **bool** | True if this event has online meeting information (that is, onlineMeeting points to an onlineMeetingInfo resource), false otherwise. Default is false (onlineMeeting is null). Optional.  After you set isOnlineMeeting to true, Microsoft Graph initializes onlineMeeting. Subsequently, Outlook ignores any further changes to isOnlineMeeting, and the meeting remains available online. | [optional] 
**is_organizer** | **bool** | Set to true if the calendar owner (specified by the owner property of the calendar) is the organizer of the event (specified by the organizer property of the event). It also applies if a delegate organized the event on behalf of the owner. | [optional] 
**is_reminder_on** | **bool** | Set to true if an alert is set to remind the user of the event. | [optional] 
**location** | [**MicrosoftGraphLocation**](MicrosoftGraphLocation.md) |  | [optional] 
**locations** | [**List[MicrosoftGraphLocation]**](MicrosoftGraphLocation.md) | The locations where the event is held or attended from. The location and locations properties always correspond with each other. If you update the location property, any prior locations in the locations collection are removed and replaced by the new location value. | [optional] 
**online_meeting** | [**MicrosoftGraphOnlineMeetingInfo**](MicrosoftGraphOnlineMeetingInfo.md) |  | [optional] 
**online_meeting_provider** | [**MicrosoftGraphOnlineMeetingProviderType**](MicrosoftGraphOnlineMeetingProviderType.md) |  | [optional] 
**online_meeting_url** | **str** | A URL for an online meeting. The property is set only when an organizer specifies in Outlook that an event is an online meeting such as Skype. Read-only.To access the URL to join an online meeting, use joinUrl which is exposed via the onlineMeeting property of the event. The onlineMeetingUrl property will be deprecated in the future. | [optional] 
**organizer** | [**MicrosoftGraphRecipient**](MicrosoftGraphRecipient.md) |  | [optional] 
**original_end_time_zone** | **str** | The end time zone that was set when the event was created. A value of tzone://Microsoft/Custom indicates that a legacy custom time zone was set in desktop Outlook. | [optional] 
**original_start** | **datetime** | Represents the start time of an event when it&#39;s initially created as an occurrence or exception in a recurring series. This property is not returned for events that are single instances. Its date and time information is expressed in ISO 8601 format and is always in UTC. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z | [optional] 
**original_start_time_zone** | **str** | The start time zone that was set when the event was created. A value of tzone://Microsoft/Custom indicates that a legacy custom time zone was set in desktop Outlook. | [optional] 
**recurrence** | [**MicrosoftGraphPatternedRecurrence**](MicrosoftGraphPatternedRecurrence.md) |  | [optional] 
**reminder_minutes_before_start** | **float** | The number of minutes before the event start time that the reminder alert occurs. | [optional] 
**response_requested** | **bool** | Default is true, which represents the organizer would like an invitee to send a response to the event. | [optional] 
**response_status** | [**MicrosoftGraphResponseStatus**](MicrosoftGraphResponseStatus.md) |  | [optional] 
**sensitivity** | [**MicrosoftGraphSensitivity**](MicrosoftGraphSensitivity.md) |  | [optional] 
**series_master_id** | **str** | The ID for the recurring series master item, if this event is part of a recurring series. | [optional] 
**show_as** | [**MicrosoftGraphFreeBusyStatus**](MicrosoftGraphFreeBusyStatus.md) |  | [optional] 
**start** | [**MicrosoftGraphDateTimeTimeZone**](MicrosoftGraphDateTimeTimeZone.md) |  | [optional] 
**subject** | **str** | The text of the event&#39;s subject line. | [optional] 
**transaction_id** | **str** | A custom identifier specified by a client app for the server to avoid redundant POST operations in case of client retries to create the same event. It&#39;s useful when low network connectivity causes the client to time out before receiving a response from the server for the client&#39;s prior create-event request. After you set transactionId when creating an event, you can&#39;t change transactionId in a subsequent update. This property is only returned in a response payload if an app has set it. Optional. | [optional] 
**type** | [**MicrosoftGraphEventType**](MicrosoftGraphEventType.md) |  | [optional] 
**web_link** | **str** | The URL to open the event in Outlook on the web.Outlook on the web opens the event in the browser if you are signed in to your mailbox. Otherwise, Outlook on the web prompts you to sign in.This URL can&#39;t be accessed from within an iFrame. | [optional] 
**attachments** | [**List[MicrosoftGraphAttachment]**](MicrosoftGraphAttachment.md) | The collection of FileAttachment, ItemAttachment, and referenceAttachment attachments for the event. Navigation property. Read-only. Nullable. | [optional] 
**calendar** | [**MicrosoftGraphCalendar**](MicrosoftGraphCalendar.md) |  | [optional] 
**exception_occurrences** | [**List[MicrosoftGraphEvent]**](MicrosoftGraphEvent.md) | Contains the id property values of the event instances that are exceptions in a recurring series.Exceptions can differ from other occurrences in a recurring series, such as the subject, start or end times, or attendees. Exceptions don&#39;t include canceled occurrences.Returned only on $select and $expand in a GET operation that specifies the ID (seriesMasterId property value) of a series master event. | [optional] 
**extensions** | [**List[MicrosoftGraphExtension]**](MicrosoftGraphExtension.md) | The collection of open extensions defined for the event. Nullable. | [optional] 
**instances** | [**List[MicrosoftGraphEvent]**](MicrosoftGraphEvent.md) | The occurrences of a recurring series, if the event is a series master. This property includes occurrences that are part of the recurrence pattern, and exceptions modified, but doesn&#39;t include occurrences canceled from the series. Navigation property. Read-only. Nullable. | [optional] 
**multi_value_extended_properties** | [**List[MicrosoftGraphMultiValueLegacyExtendedProperty]**](MicrosoftGraphMultiValueLegacyExtendedProperty.md) | The collection of multi-value extended properties defined for the event. Read-only. Nullable. | [optional] 
**single_value_extended_properties** | [**List[MicrosoftGraphSingleValueLegacyExtendedProperty]**](MicrosoftGraphSingleValueLegacyExtendedProperty.md) | The collection of single-value extended properties defined for the event. Read-only. Nullable. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_event import MicrosoftGraphEvent

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphEvent from a JSON string
microsoft_graph_event_instance = MicrosoftGraphEvent.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphEvent.to_json())

# convert the object into a dict
microsoft_graph_event_dict = microsoft_graph_event_instance.to_dict()
# create an instance of MicrosoftGraphEvent from a dict
microsoft_graph_event_from_dict = MicrosoftGraphEvent.from_dict(microsoft_graph_event_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


