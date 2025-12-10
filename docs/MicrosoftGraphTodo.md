# MicrosoftGraphTodo


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**lists** | [**List[MicrosoftGraphTodoTaskList]**](MicrosoftGraphTodoTaskList.md) | The task lists in the users mailbox. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_todo import MicrosoftGraphTodo

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphTodo from a JSON string
microsoft_graph_todo_instance = MicrosoftGraphTodo.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphTodo.to_json())

# convert the object into a dict
microsoft_graph_todo_dict = microsoft_graph_todo_instance.to_dict()
# create an instance of MicrosoftGraphTodo from a dict
microsoft_graph_todo_from_dict = MicrosoftGraphTodo.from_dict(microsoft_graph_todo_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


