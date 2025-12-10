# MicrosoftGraphPlannerPlanContainer


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**container_id** | **str** | The identifier of the resource that contains the plan. Optional. | [optional] 
**type** | [**MicrosoftGraphPlannerContainerType**](MicrosoftGraphPlannerContainerType.md) |  | [optional] 
**url** | **str** | The full canonical URL of the container. Optional. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_planner_plan_container import MicrosoftGraphPlannerPlanContainer

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphPlannerPlanContainer from a JSON string
microsoft_graph_planner_plan_container_instance = MicrosoftGraphPlannerPlanContainer.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphPlannerPlanContainer.to_json())

# convert the object into a dict
microsoft_graph_planner_plan_container_dict = microsoft_graph_planner_plan_container_instance.to_dict()
# create an instance of MicrosoftGraphPlannerPlanContainer from a dict
microsoft_graph_planner_plan_container_from_dict = MicrosoftGraphPlannerPlanContainer.from_dict(microsoft_graph_planner_plan_container_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


