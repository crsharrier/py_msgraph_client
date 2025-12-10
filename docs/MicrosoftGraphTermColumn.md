# MicrosoftGraphTermColumn


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**allow_multiple_values** | **bool** | Specifies whether the column allows more than one value. | [optional] 
**show_fully_qualified_name** | **bool** | Specifies whether to display the entire term path or only the term label. | [optional] 
**parent_term** | [**MicrosoftGraphTermStoreTerm**](MicrosoftGraphTermStoreTerm.md) |  | [optional] 
**term_set** | [**MicrosoftGraphTermStoreSet**](MicrosoftGraphTermStoreSet.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_term_column import MicrosoftGraphTermColumn

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphTermColumn from a JSON string
microsoft_graph_term_column_instance = MicrosoftGraphTermColumn.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphTermColumn.to_json())

# convert the object into a dict
microsoft_graph_term_column_dict = microsoft_graph_term_column_instance.to_dict()
# create an instance of MicrosoftGraphTermColumn from a dict
microsoft_graph_term_column_from_dict = MicrosoftGraphTermColumn.from_dict(microsoft_graph_term_column_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


