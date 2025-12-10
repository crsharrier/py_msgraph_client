# MicrosoftGraphPlannerPlanDetails


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**category_descriptions** | [**MicrosoftGraphPlannerCategoryDescriptions**](MicrosoftGraphPlannerCategoryDescriptions.md) |  | [optional] 
**shared_with** | **Dict[str, object]** |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_planner_plan_details import MicrosoftGraphPlannerPlanDetails

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphPlannerPlanDetails from a JSON string
microsoft_graph_planner_plan_details_instance = MicrosoftGraphPlannerPlanDetails.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphPlannerPlanDetails.to_json())

# convert the object into a dict
microsoft_graph_planner_plan_details_dict = microsoft_graph_planner_plan_details_instance.to_dict()
# create an instance of MicrosoftGraphPlannerPlanDetails from a dict
microsoft_graph_planner_plan_details_from_dict = MicrosoftGraphPlannerPlanDetails.from_dict(microsoft_graph_planner_plan_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


