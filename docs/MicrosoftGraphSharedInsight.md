# MicrosoftGraphSharedInsight


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**last_shared** | [**MicrosoftGraphSharingDetail**](MicrosoftGraphSharingDetail.md) |  | [optional] 
**resource_reference** | [**MicrosoftGraphResourceReference**](MicrosoftGraphResourceReference.md) |  | [optional] 
**resource_visualization** | [**MicrosoftGraphResourceVisualization**](MicrosoftGraphResourceVisualization.md) |  | [optional] 
**sharing_history** | [**List[MicrosoftGraphSharingDetail]**](MicrosoftGraphSharingDetail.md) |  | [optional] 
**last_shared_method** | [**MicrosoftGraphEntity**](MicrosoftGraphEntity.md) |  | [optional] 
**resource** | [**MicrosoftGraphEntity**](MicrosoftGraphEntity.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_shared_insight import MicrosoftGraphSharedInsight

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphSharedInsight from a JSON string
microsoft_graph_shared_insight_instance = MicrosoftGraphSharedInsight.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphSharedInsight.to_json())

# convert the object into a dict
microsoft_graph_shared_insight_dict = microsoft_graph_shared_insight_instance.to_dict()
# create an instance of MicrosoftGraphSharedInsight from a dict
microsoft_graph_shared_insight_from_dict = MicrosoftGraphSharedInsight.from_dict(microsoft_graph_shared_insight_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


