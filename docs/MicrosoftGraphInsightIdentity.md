# MicrosoftGraphInsightIdentity


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**address** | **str** | The email address of the user who shared the item. | [optional] 
**display_name** | **str** | The display name of the user who shared the item. | [optional] 
**id** | **str** | The ID of the user who shared the item. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_insight_identity import MicrosoftGraphInsightIdentity

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphInsightIdentity from a JSON string
microsoft_graph_insight_identity_instance = MicrosoftGraphInsightIdentity.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphInsightIdentity.to_json())

# convert the object into a dict
microsoft_graph_insight_identity_dict = microsoft_graph_insight_identity_instance.to_dict()
# create an instance of MicrosoftGraphInsightIdentity from a dict
microsoft_graph_insight_identity_from_dict = MicrosoftGraphInsightIdentity.from_dict(microsoft_graph_insight_identity_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


