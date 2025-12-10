# MicrosoftGraphPlannerAssignedToTaskBoardTaskFormat


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**order_hints_by_assignee** | **Dict[str, object]** |  | [optional] 
**unassigned_order_hint** | **str** | Hint value used to order the task on the AssignedTo view of the Task Board when the task isn&#39;t assigned to anyone, or if the orderHintsByAssignee dictionary doesn&#39;t provide an order hint for the user the task is assigned to. The format is defined as outlined here. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_planner_assigned_to_task_board_task_format import MicrosoftGraphPlannerAssignedToTaskBoardTaskFormat

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphPlannerAssignedToTaskBoardTaskFormat from a JSON string
microsoft_graph_planner_assigned_to_task_board_task_format_instance = MicrosoftGraphPlannerAssignedToTaskBoardTaskFormat.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphPlannerAssignedToTaskBoardTaskFormat.to_json())

# convert the object into a dict
microsoft_graph_planner_assigned_to_task_board_task_format_dict = microsoft_graph_planner_assigned_to_task_board_task_format_instance.to_dict()
# create an instance of MicrosoftGraphPlannerAssignedToTaskBoardTaskFormat from a dict
microsoft_graph_planner_assigned_to_task_board_task_format_from_dict = MicrosoftGraphPlannerAssignedToTaskBoardTaskFormat.from_dict(microsoft_graph_planner_assigned_to_task_board_task_format_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


