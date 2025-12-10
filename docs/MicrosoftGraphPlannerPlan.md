# MicrosoftGraphPlannerPlan


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**container** | [**MicrosoftGraphPlannerPlanContainer**](MicrosoftGraphPlannerPlanContainer.md) |  | [optional] 
**created_by** | [**MicrosoftGraphIdentitySet**](MicrosoftGraphIdentitySet.md) |  | [optional] 
**created_date_time** | **datetime** | Read-only. Date and time at which the plan is created. The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z | [optional] 
**owner** | **str** | Use the container property instead. ID of the group that owns the plan. After it&#39;s set, this property can’t be updated. This property won&#39;t return a valid group ID if the container of the plan isn&#39;t a group. | [optional] 
**title** | **str** | Required. Title of the plan. | [optional] 
**buckets** | [**List[MicrosoftGraphPlannerBucket]**](MicrosoftGraphPlannerBucket.md) | Read-only. Nullable. Collection of buckets in the plan. | [optional] 
**details** | [**MicrosoftGraphPlannerPlanDetails**](MicrosoftGraphPlannerPlanDetails.md) |  | [optional] 
**tasks** | [**List[MicrosoftGraphPlannerTask]**](MicrosoftGraphPlannerTask.md) | Read-only. Nullable. Collection of tasks in the plan. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_planner_plan import MicrosoftGraphPlannerPlan

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphPlannerPlan from a JSON string
microsoft_graph_planner_plan_instance = MicrosoftGraphPlannerPlan.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphPlannerPlan.to_json())

# convert the object into a dict
microsoft_graph_planner_plan_dict = microsoft_graph_planner_plan_instance.to_dict()
# create an instance of MicrosoftGraphPlannerPlan from a dict
microsoft_graph_planner_plan_from_dict = MicrosoftGraphPlannerPlan.from_dict(microsoft_graph_planner_plan_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


