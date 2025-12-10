# MicrosoftGraphOnenoteEntityBaseModel


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**var_self** | **str** | The endpoint where you can get details about the page. Read-only. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_onenote_entity_base_model import MicrosoftGraphOnenoteEntityBaseModel

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphOnenoteEntityBaseModel from a JSON string
microsoft_graph_onenote_entity_base_model_instance = MicrosoftGraphOnenoteEntityBaseModel.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphOnenoteEntityBaseModel.to_json())

# convert the object into a dict
microsoft_graph_onenote_entity_base_model_dict = microsoft_graph_onenote_entity_base_model_instance.to_dict()
# create an instance of MicrosoftGraphOnenoteEntityBaseModel from a dict
microsoft_graph_onenote_entity_base_model_from_dict = MicrosoftGraphOnenoteEntityBaseModel.from_dict(microsoft_graph_onenote_entity_base_model_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


