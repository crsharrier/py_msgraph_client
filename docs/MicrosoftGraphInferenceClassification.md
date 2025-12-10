# MicrosoftGraphInferenceClassification


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**overrides** | [**List[MicrosoftGraphInferenceClassificationOverride]**](MicrosoftGraphInferenceClassificationOverride.md) | A set of overrides for a user to always classify messages from specific senders in certain ways: focused, or other. Read-only. Nullable. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_inference_classification import MicrosoftGraphInferenceClassification

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphInferenceClassification from a JSON string
microsoft_graph_inference_classification_instance = MicrosoftGraphInferenceClassification.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphInferenceClassification.to_json())

# convert the object into a dict
microsoft_graph_inference_classification_dict = microsoft_graph_inference_classification_instance.to_dict()
# create an instance of MicrosoftGraphInferenceClassification from a dict
microsoft_graph_inference_classification_from_dict = MicrosoftGraphInferenceClassification.from_dict(microsoft_graph_inference_classification_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


