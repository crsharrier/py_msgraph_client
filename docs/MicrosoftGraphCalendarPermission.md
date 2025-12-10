# MicrosoftGraphCalendarPermission


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**allowed_roles** | [**List[MicrosoftGraphCalendarRoleType]**](MicrosoftGraphCalendarRoleType.md) | List of allowed sharing or delegating permission levels for the calendar. Possible values are: none, freeBusyRead, limitedRead, read, write, delegateWithoutPrivateEventAccess, delegateWithPrivateEventAccess, custom. | [optional] 
**email_address** | [**MicrosoftGraphEmailAddress**](MicrosoftGraphEmailAddress.md) |  | [optional] 
**is_inside_organization** | **bool** | True if the user in context (recipient or delegate) is inside the same organization as the calendar owner. | [optional] 
**is_removable** | **bool** | True if the user can be removed from the list of recipients or delegates for the specified calendar, false otherwise. The &#39;My organization&#39; user determines the permissions other people within your organization have to the given calendar. You can&#39;t remove &#39;My organization&#39; as a share recipient to a calendar. | [optional] 
**role** | [**MicrosoftGraphCalendarRoleType**](MicrosoftGraphCalendarRoleType.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_calendar_permission import MicrosoftGraphCalendarPermission

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphCalendarPermission from a JSON string
microsoft_graph_calendar_permission_instance = MicrosoftGraphCalendarPermission.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphCalendarPermission.to_json())

# convert the object into a dict
microsoft_graph_calendar_permission_dict = microsoft_graph_calendar_permission_instance.to_dict()
# create an instance of MicrosoftGraphCalendarPermission from a dict
microsoft_graph_calendar_permission_from_dict = MicrosoftGraphCalendarPermission.from_dict(microsoft_graph_calendar_permission_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


