# MicrosoftGraphInferenceClassificationOverride


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**classify_as** | [**MicrosoftGraphInferenceClassificationType**](MicrosoftGraphInferenceClassificationType.md) |  | [optional] 
**sender_email_address** | [**MicrosoftGraphEmailAddress**](MicrosoftGraphEmailAddress.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_inference_classification_override import MicrosoftGraphInferenceClassificationOverride

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphInferenceClassificationOverride from a JSON string
microsoft_graph_inference_classification_override_instance = MicrosoftGraphInferenceClassificationOverride.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphInferenceClassificationOverride.to_json())

# convert the object into a dict
microsoft_graph_inference_classification_override_dict = microsoft_graph_inference_classification_override_instance.to_dict()
# create an instance of MicrosoftGraphInferenceClassificationOverride from a dict
microsoft_graph_inference_classification_override_from_dict = MicrosoftGraphInferenceClassificationOverride.from_dict(microsoft_graph_inference_classification_override_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


