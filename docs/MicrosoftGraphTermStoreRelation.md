# MicrosoftGraphTermStoreRelation


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**relationship** | [**MicrosoftGraphTermStoreRelationType**](MicrosoftGraphTermStoreRelationType.md) |  | [optional] 
**from_term** | [**MicrosoftGraphTermStoreTerm**](MicrosoftGraphTermStoreTerm.md) |  | [optional] 
**set** | [**MicrosoftGraphTermStoreSet**](MicrosoftGraphTermStoreSet.md) |  | [optional] 
**to_term** | [**MicrosoftGraphTermStoreTerm**](MicrosoftGraphTermStoreTerm.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_term_store_relation import MicrosoftGraphTermStoreRelation

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphTermStoreRelation from a JSON string
microsoft_graph_term_store_relation_instance = MicrosoftGraphTermStoreRelation.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphTermStoreRelation.to_json())

# convert the object into a dict
microsoft_graph_term_store_relation_dict = microsoft_graph_term_store_relation_instance.to_dict()
# create an instance of MicrosoftGraphTermStoreRelation from a dict
microsoft_graph_term_store_relation_from_dict = MicrosoftGraphTermStoreRelation.from_dict(microsoft_graph_term_store_relation_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


