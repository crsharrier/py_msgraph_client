# MicrosoftGraphPlannerTask


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**active_checklist_item_count** | **float** | Number of checklist items with value set to false, representing incomplete items. | [optional] 
**applied_categories** | **Dict[str, object]** |  | [optional] 
**assignee_priority** | **str** | Hint used to order items of this type in a list view. The format is defined as outlined here. | [optional] 
**assignments** | **Dict[str, object]** |  | [optional] 
**bucket_id** | **str** | Bucket ID to which the task belongs. The bucket needs to be in the plan that the task is in. It&#39;s 28 characters long and case-sensitive. Format validation is done on the service. | [optional] 
**checklist_item_count** | **float** | Number of checklist items that are present on the task. | [optional] 
**completed_by** | [**MicrosoftGraphIdentitySet**](MicrosoftGraphIdentitySet.md) |  | [optional] 
**completed_date_time** | **datetime** | Read-only. Date and time at which the &#39;percentComplete&#39; of the task is set to &#39;100&#39;. The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z | [optional] 
**conversation_thread_id** | **str** | Thread ID of the conversation on the task. This is the ID of the conversation thread object created in the group. | [optional] 
**created_by** | [**MicrosoftGraphIdentitySet**](MicrosoftGraphIdentitySet.md) |  | [optional] 
**created_date_time** | **datetime** | Read-only. Date and time at which the task is created. The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z | [optional] 
**due_date_time** | **datetime** | Date and time at which the task is due. The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z | [optional] 
**has_description** | **bool** | Read-only. Value is true if the details object of the task has a nonempty description and false otherwise. | [optional] 
**order_hint** | **str** | Hint used to order items of this type in a list view. The format is defined as outlined here. | [optional] 
**percent_complete** | **float** | Percentage of task completion. When set to 100, the task is considered completed. | [optional] 
**plan_id** | **str** | Plan ID to which the task belongs. | [optional] 
**preview_type** | [**MicrosoftGraphPlannerPreviewType**](MicrosoftGraphPlannerPreviewType.md) |  | [optional] 
**priority** | **float** | Priority of the task. The valid range of values is between 0 and 10, with the increasing value being lower priority (0 has the highest priority and 10 has the lowest priority).  Currently, Planner interprets values 0 and 1 as &#39;urgent&#39;, 2, 3 and 4 as &#39;important&#39;, 5, 6, and 7 as &#39;medium&#39;, and 8, 9, and 10 as &#39;low&#39;.  Additionally, Planner sets the value 1 for &#39;urgent&#39;, 3 for &#39;important&#39;, 5 for &#39;medium&#39;, and 9 for &#39;low&#39;. | [optional] 
**reference_count** | **float** | Number of external references that exist on the task. | [optional] 
**start_date_time** | **datetime** | Date and time at which the task starts. The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z | [optional] 
**title** | **str** | Title of the task. | [optional] 
**assigned_to_task_board_format** | [**MicrosoftGraphPlannerAssignedToTaskBoardTaskFormat**](MicrosoftGraphPlannerAssignedToTaskBoardTaskFormat.md) |  | [optional] 
**bucket_task_board_format** | [**MicrosoftGraphPlannerBucketTaskBoardTaskFormat**](MicrosoftGraphPlannerBucketTaskBoardTaskFormat.md) |  | [optional] 
**details** | [**MicrosoftGraphPlannerTaskDetails**](MicrosoftGraphPlannerTaskDetails.md) |  | [optional] 
**progress_task_board_format** | [**MicrosoftGraphPlannerProgressTaskBoardTaskFormat**](MicrosoftGraphPlannerProgressTaskBoardTaskFormat.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_planner_task import MicrosoftGraphPlannerTask

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphPlannerTask from a JSON string
microsoft_graph_planner_task_instance = MicrosoftGraphPlannerTask.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphPlannerTask.to_json())

# convert the object into a dict
microsoft_graph_planner_task_dict = microsoft_graph_planner_task_instance.to_dict()
# create an instance of MicrosoftGraphPlannerTask from a dict
microsoft_graph_planner_task_from_dict = MicrosoftGraphPlannerTask.from_dict(microsoft_graph_planner_task_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


