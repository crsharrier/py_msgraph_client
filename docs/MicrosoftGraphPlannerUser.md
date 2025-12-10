# MicrosoftGraphPlannerUser


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**plans** | [**List[MicrosoftGraphPlannerPlan]**](MicrosoftGraphPlannerPlan.md) | Read-only. Nullable. Returns the plannerTasks assigned to the user. | [optional] 
**tasks** | [**List[MicrosoftGraphPlannerTask]**](MicrosoftGraphPlannerTask.md) | Read-only. Nullable. Returns the plannerPlans shared with the user. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_planner_user import MicrosoftGraphPlannerUser

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphPlannerUser from a JSON string
microsoft_graph_planner_user_instance = MicrosoftGraphPlannerUser.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphPlannerUser.to_json())

# convert the object into a dict
microsoft_graph_planner_user_dict = microsoft_graph_planner_user_instance.to_dict()
# create an instance of MicrosoftGraphPlannerUser from a dict
microsoft_graph_planner_user_from_dict = MicrosoftGraphPlannerUser.from_dict(microsoft_graph_planner_user_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


