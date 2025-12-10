# MicrosoftGraphTodoTask


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**body** | [**MicrosoftGraphItemBody**](MicrosoftGraphItemBody.md) |  | [optional] 
**body_last_modified_date_time** | **datetime** | The date and time when the task body was last modified. By default, it is in UTC. You can provide a custom time zone in the request header. The property value uses ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2020 would look like this: &#39;2020-01-01T00:00:00Z&#39;. | [optional] 
**categories** | **List[Optional[str]]** | The categories associated with the task. Each category corresponds to the displayName property of an outlookCategory that the user has defined. | [optional] 
**completed_date_time** | [**MicrosoftGraphDateTimeTimeZone**](MicrosoftGraphDateTimeTimeZone.md) |  | [optional] 
**created_date_time** | **datetime** | The date and time when the task was created. By default, it is in UTC. You can provide a custom time zone in the request header. The property value uses ISO 8601 format. For example, midnight UTC on Jan 1, 2020 would look like this: &#39;2020-01-01T00:00:00Z&#39;. | [optional] 
**due_date_time** | [**MicrosoftGraphDateTimeTimeZone**](MicrosoftGraphDateTimeTimeZone.md) |  | [optional] 
**has_attachments** | **bool** | Indicates whether the task has attachments. | [optional] 
**importance** | [**MicrosoftGraphImportance**](MicrosoftGraphImportance.md) |  | [optional] 
**is_reminder_on** | **bool** | Set to true if an alert is set to remind the user of the task. | [optional] 
**last_modified_date_time** | **datetime** | The date and time when the task was last modified. By default, it is in UTC. You can provide a custom time zone in the request header. The property value uses ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2020 would look like this: &#39;2020-01-01T00:00:00Z&#39;. | [optional] 
**recurrence** | [**MicrosoftGraphPatternedRecurrence**](MicrosoftGraphPatternedRecurrence.md) |  | [optional] 
**reminder_date_time** | [**MicrosoftGraphDateTimeTimeZone**](MicrosoftGraphDateTimeTimeZone.md) |  | [optional] 
**start_date_time** | [**MicrosoftGraphDateTimeTimeZone**](MicrosoftGraphDateTimeTimeZone.md) |  | [optional] 
**status** | [**MicrosoftGraphTaskStatus**](MicrosoftGraphTaskStatus.md) |  | [optional] 
**title** | **str** | A brief description of the task. | [optional] 
**attachments** | [**List[MicrosoftGraphAttachmentBase]**](MicrosoftGraphAttachmentBase.md) | A collection of file attachments for the task. | [optional] 
**attachment_sessions** | [**List[MicrosoftGraphAttachmentSession]**](MicrosoftGraphAttachmentSession.md) |  | [optional] 
**checklist_items** | [**List[MicrosoftGraphChecklistItem]**](MicrosoftGraphChecklistItem.md) | A collection of checklistItems linked to a task. | [optional] 
**extensions** | [**List[MicrosoftGraphExtension]**](MicrosoftGraphExtension.md) | The collection of open extensions defined for the task. Nullable. | [optional] 
**linked_resources** | [**List[MicrosoftGraphLinkedResource]**](MicrosoftGraphLinkedResource.md) | A collection of resources linked to the task. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_todo_task import MicrosoftGraphTodoTask

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphTodoTask from a JSON string
microsoft_graph_todo_task_instance = MicrosoftGraphTodoTask.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphTodoTask.to_json())

# convert the object into a dict
microsoft_graph_todo_task_dict = microsoft_graph_todo_task_instance.to_dict()
# create an instance of MicrosoftGraphTodoTask from a dict
microsoft_graph_todo_task_from_dict = MicrosoftGraphTodoTask.from_dict(microsoft_graph_todo_task_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


