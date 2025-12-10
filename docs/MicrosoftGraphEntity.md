# MicrosoftGraphEntity


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_entity import MicrosoftGraphEntity

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphEntity from a JSON string
microsoft_graph_entity_instance = MicrosoftGraphEntity.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphEntity.to_json())

# convert the object into a dict
microsoft_graph_entity_dict = microsoft_graph_entity_instance.to_dict()
# create an instance of MicrosoftGraphEntity from a dict
microsoft_graph_entity_from_dict = MicrosoftGraphEntity.from_dict(microsoft_graph_entity_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


