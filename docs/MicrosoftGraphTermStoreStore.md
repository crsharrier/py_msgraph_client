# MicrosoftGraphTermStoreStore


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**default_language_tag** | **str** | Default language of the term store. | [optional] 
**language_tags** | **List[str]** | List of languages for the term store. | [optional] 
**groups** | [**List[MicrosoftGraphTermStoreGroup]**](MicrosoftGraphTermStoreGroup.md) | Collection of all groups available in the term store. | [optional] 
**sets** | [**List[MicrosoftGraphTermStoreSet]**](MicrosoftGraphTermStoreSet.md) | Collection of all sets available in the term store. This relationship can only be used to load a specific term set. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_term_store_store import MicrosoftGraphTermStoreStore

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphTermStoreStore from a JSON string
microsoft_graph_term_store_store_instance = MicrosoftGraphTermStoreStore.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphTermStoreStore.to_json())

# convert the object into a dict
microsoft_graph_term_store_store_dict = microsoft_graph_term_store_store_instance.to_dict()
# create an instance of MicrosoftGraphTermStoreStore from a dict
microsoft_graph_term_store_store_from_dict = MicrosoftGraphTermStoreStore.from_dict(microsoft_graph_term_store_store_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


