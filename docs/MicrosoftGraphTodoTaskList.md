# MicrosoftGraphTodoTaskList


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**display_name** | **str** | The name of the task list. | [optional] 
**is_owner** | **bool** | True if the user is owner of the given task list. | [optional] 
**is_shared** | **bool** | True if the task list is shared with other users | [optional] 
**wellknown_list_name** | [**MicrosoftGraphWellknownListName**](MicrosoftGraphWellknownListName.md) |  | [optional] 
**extensions** | [**List[MicrosoftGraphExtension]**](MicrosoftGraphExtension.md) | The collection of open extensions defined for the task list. Nullable. | [optional] 
**tasks** | [**List[MicrosoftGraphTodoTask]**](MicrosoftGraphTodoTask.md) | The tasks in this task list. Read-only. Nullable. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_todo_task_list import MicrosoftGraphTodoTaskList

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphTodoTaskList from a JSON string
microsoft_graph_todo_task_list_instance = MicrosoftGraphTodoTaskList.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphTodoTaskList.to_json())

# convert the object into a dict
microsoft_graph_todo_task_list_dict = microsoft_graph_todo_task_list_instance.to_dict()
# create an instance of MicrosoftGraphTodoTaskList from a dict
microsoft_graph_todo_task_list_from_dict = MicrosoftGraphTodoTaskList.from_dict(microsoft_graph_todo_task_list_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


