# MicrosoftGraphTermStoreTerm


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**created_date_time** | **datetime** | Date and time of term creation. Read-only. | [optional] 
**descriptions** | [**List[MicrosoftGraphTermStoreLocalizedDescription]**](MicrosoftGraphTermStoreLocalizedDescription.md) | Description about term that is dependent on the languageTag. | [optional] 
**labels** | [**List[MicrosoftGraphTermStoreLocalizedLabel]**](MicrosoftGraphTermStoreLocalizedLabel.md) | Label metadata for a term. | [optional] 
**last_modified_date_time** | **datetime** | Last date and time of term modification. Read-only. | [optional] 
**properties** | [**List[MicrosoftGraphKeyValue]**](MicrosoftGraphKeyValue.md) | Collection of properties on the term. | [optional] 
**children** | [**List[MicrosoftGraphTermStoreTerm]**](MicrosoftGraphTermStoreTerm.md) | Children of current term. | [optional] 
**relations** | [**List[MicrosoftGraphTermStoreRelation]**](MicrosoftGraphTermStoreRelation.md) | To indicate which terms are related to the current term as either pinned or reused. | [optional] 
**set** | [**MicrosoftGraphTermStoreSet**](MicrosoftGraphTermStoreSet.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_term_store_term import MicrosoftGraphTermStoreTerm

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphTermStoreTerm from a JSON string
microsoft_graph_term_store_term_instance = MicrosoftGraphTermStoreTerm.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphTermStoreTerm.to_json())

# convert the object into a dict
microsoft_graph_term_store_term_dict = microsoft_graph_term_store_term_instance.to_dict()
# create an instance of MicrosoftGraphTermStoreTerm from a dict
microsoft_graph_term_store_term_from_dict = MicrosoftGraphTermStoreTerm.from_dict(microsoft_graph_term_store_term_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


