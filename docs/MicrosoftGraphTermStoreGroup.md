# MicrosoftGraphTermStoreGroup


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**created_date_time** | **datetime** | Date and time of the group creation. Read-only. | [optional] 
**description** | **str** | Description that gives details on the term usage. | [optional] 
**display_name** | **str** | Name of the group. | [optional] 
**parent_site_id** | **str** | ID of the parent site of this group. | [optional] 
**scope** | [**MicrosoftGraphTermStoreTermGroupScope**](MicrosoftGraphTermStoreTermGroupScope.md) |  | [optional] 
**sets** | [**List[MicrosoftGraphTermStoreSet]**](MicrosoftGraphTermStoreSet.md) | All sets under the group in a term [store]. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_term_store_group import MicrosoftGraphTermStoreGroup

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphTermStoreGroup from a JSON string
microsoft_graph_term_store_group_instance = MicrosoftGraphTermStoreGroup.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphTermStoreGroup.to_json())

# convert the object into a dict
microsoft_graph_term_store_group_dict = microsoft_graph_term_store_group_instance.to_dict()
# create an instance of MicrosoftGraphTermStoreGroup from a dict
microsoft_graph_term_store_group_from_dict = MicrosoftGraphTermStoreGroup.from_dict(microsoft_graph_term_store_group_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


