# MicrosoftGraphPlannerGroup


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**plans** | [**List[MicrosoftGraphPlannerPlan]**](MicrosoftGraphPlannerPlan.md) | Read-only. Nullable. Returns the plannerPlans owned by the group. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_planner_group import MicrosoftGraphPlannerGroup

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphPlannerGroup from a JSON string
microsoft_graph_planner_group_instance = MicrosoftGraphPlannerGroup.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphPlannerGroup.to_json())

# convert the object into a dict
microsoft_graph_planner_group_dict = microsoft_graph_planner_group_instance.to_dict()
# create an instance of MicrosoftGraphPlannerGroup from a dict
microsoft_graph_planner_group_from_dict = MicrosoftGraphPlannerGroup.from_dict(microsoft_graph_planner_group_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


