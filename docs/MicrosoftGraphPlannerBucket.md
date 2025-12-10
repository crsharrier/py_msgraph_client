# MicrosoftGraphPlannerBucket


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**name** | **str** | Name of the bucket. | [optional] 
**order_hint** | **str** | Hint used to order items of this type in a list view. For details about the supported format, see Using order hints in Planner. | [optional] 
**plan_id** | **str** | Plan ID to which the bucket belongs. | [optional] 
**tasks** | [**List[MicrosoftGraphPlannerTask]**](MicrosoftGraphPlannerTask.md) | Read-only. Nullable. The collection of tasks in the bucket. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_planner_bucket import MicrosoftGraphPlannerBucket

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphPlannerBucket from a JSON string
microsoft_graph_planner_bucket_instance = MicrosoftGraphPlannerBucket.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphPlannerBucket.to_json())

# convert the object into a dict
microsoft_graph_planner_bucket_dict = microsoft_graph_planner_bucket_instance.to_dict()
# create an instance of MicrosoftGraphPlannerBucket from a dict
microsoft_graph_planner_bucket_from_dict = MicrosoftGraphPlannerBucket.from_dict(microsoft_graph_planner_bucket_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


