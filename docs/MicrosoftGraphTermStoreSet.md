# MicrosoftGraphTermStoreSet


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**created_date_time** | **datetime** | Date and time of set creation. Read-only. | [optional] 
**description** | **str** | Description that gives details on the term usage. | [optional] 
**localized_names** | [**List[MicrosoftGraphTermStoreLocalizedName]**](MicrosoftGraphTermStoreLocalizedName.md) | Name of the set for each languageTag. | [optional] 
**properties** | [**List[MicrosoftGraphKeyValue]**](MicrosoftGraphKeyValue.md) | Custom properties for the set. | [optional] 
**children** | [**List[MicrosoftGraphTermStoreTerm]**](MicrosoftGraphTermStoreTerm.md) | Children terms of set in term [store]. | [optional] 
**parent_group** | [**MicrosoftGraphTermStoreGroup**](MicrosoftGraphTermStoreGroup.md) |  | [optional] 
**relations** | [**List[MicrosoftGraphTermStoreRelation]**](MicrosoftGraphTermStoreRelation.md) | Indicates which terms have been pinned or reused directly under the set. | [optional] 
**terms** | [**List[MicrosoftGraphTermStoreTerm]**](MicrosoftGraphTermStoreTerm.md) | All the terms under the set. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_term_store_set import MicrosoftGraphTermStoreSet

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphTermStoreSet from a JSON string
microsoft_graph_term_store_set_instance = MicrosoftGraphTermStoreSet.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphTermStoreSet.to_json())

# convert the object into a dict
microsoft_graph_term_store_set_dict = microsoft_graph_term_store_set_instance.to_dict()
# create an instance of MicrosoftGraphTermStoreSet from a dict
microsoft_graph_term_store_set_from_dict = MicrosoftGraphTermStoreSet.from_dict(microsoft_graph_term_store_set_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


