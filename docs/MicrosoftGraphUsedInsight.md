# MicrosoftGraphUsedInsight


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**last_used** | [**MicrosoftGraphUsageDetails**](MicrosoftGraphUsageDetails.md) |  | [optional] 
**resource_reference** | [**MicrosoftGraphResourceReference**](MicrosoftGraphResourceReference.md) |  | [optional] 
**resource_visualization** | [**MicrosoftGraphResourceVisualization**](MicrosoftGraphResourceVisualization.md) |  | [optional] 
**resource** | [**MicrosoftGraphEntity**](MicrosoftGraphEntity.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_used_insight import MicrosoftGraphUsedInsight

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphUsedInsight from a JSON string
microsoft_graph_used_insight_instance = MicrosoftGraphUsedInsight.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphUsedInsight.to_json())

# convert the object into a dict
microsoft_graph_used_insight_dict = microsoft_graph_used_insight_instance.to_dict()
# create an instance of MicrosoftGraphUsedInsight from a dict
microsoft_graph_used_insight_from_dict = MicrosoftGraphUsedInsight.from_dict(microsoft_graph_used_insight_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


