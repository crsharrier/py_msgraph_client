# MicrosoftGraphPlannerBucketTaskBoardTaskFormat


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**order_hint** | **str** | Hint used to order tasks in the bucket view of the task board. For details about the supported format, see Using order hints in Planner. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_planner_bucket_task_board_task_format import MicrosoftGraphPlannerBucketTaskBoardTaskFormat

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphPlannerBucketTaskBoardTaskFormat from a JSON string
microsoft_graph_planner_bucket_task_board_task_format_instance = MicrosoftGraphPlannerBucketTaskBoardTaskFormat.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphPlannerBucketTaskBoardTaskFormat.to_json())

# convert the object into a dict
microsoft_graph_planner_bucket_task_board_task_format_dict = microsoft_graph_planner_bucket_task_board_task_format_instance.to_dict()
# create an instance of MicrosoftGraphPlannerBucketTaskBoardTaskFormat from a dict
microsoft_graph_planner_bucket_task_board_task_format_from_dict = MicrosoftGraphPlannerBucketTaskBoardTaskFormat.from_dict(microsoft_graph_planner_bucket_task_board_task_format_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


