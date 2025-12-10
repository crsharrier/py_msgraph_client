# MicrosoftGraphLookupColumn


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**allow_multiple_values** | **bool** | Indicates whether multiple values can be selected from the source. | [optional] 
**allow_unlimited_length** | **bool** | Indicates whether values in the column should be able to exceed the standard limit of 255 characters. | [optional] 
**column_name** | **str** | The name of the lookup source column. | [optional] 
**list_id** | **str** | The unique identifier of the lookup source list. | [optional] 
**primary_lookup_column_id** | **str** | If specified, this column is a secondary lookup, pulling an additional field from the list item looked up by the primary lookup. Use the list item looked up by the primary as the source for the column named here. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_lookup_column import MicrosoftGraphLookupColumn

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphLookupColumn from a JSON string
microsoft_graph_lookup_column_instance = MicrosoftGraphLookupColumn.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphLookupColumn.to_json())

# convert the object into a dict
microsoft_graph_lookup_column_dict = microsoft_graph_lookup_column_instance.to_dict()
# create an instance of MicrosoftGraphLookupColumn from a dict
microsoft_graph_lookup_column_from_dict = MicrosoftGraphLookupColumn.from_dict(microsoft_graph_lookup_column_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


