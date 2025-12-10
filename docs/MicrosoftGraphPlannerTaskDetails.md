# MicrosoftGraphPlannerTaskDetails


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**checklist** | **Dict[str, object]** |  | [optional] 
**description** | **str** | Description of the task. | [optional] 
**preview_type** | [**MicrosoftGraphPlannerPreviewType**](MicrosoftGraphPlannerPreviewType.md) |  | [optional] 
**references** | **Dict[str, object]** |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_planner_task_details import MicrosoftGraphPlannerTaskDetails

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphPlannerTaskDetails from a JSON string
microsoft_graph_planner_task_details_instance = MicrosoftGraphPlannerTaskDetails.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphPlannerTaskDetails.to_json())

# convert the object into a dict
microsoft_graph_planner_task_details_dict = microsoft_graph_planner_task_details_instance.to_dict()
# create an instance of MicrosoftGraphPlannerTaskDetails from a dict
microsoft_graph_planner_task_details_from_dict = MicrosoftGraphPlannerTaskDetails.from_dict(microsoft_graph_planner_task_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


