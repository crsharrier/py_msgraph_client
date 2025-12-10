# MicrosoftGraphListItemCollectionResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**value** | [**List[MicrosoftGraphListItem]**](MicrosoftGraphListItem.md) |  | [optional] 
**odata_next_link** | **str** |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_list_item_collection_response import MicrosoftGraphListItemCollectionResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphListItemCollectionResponse from a JSON string
microsoft_graph_list_item_collection_response_instance = MicrosoftGraphListItemCollectionResponse.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphListItemCollectionResponse.to_json())

# convert the object into a dict
microsoft_graph_list_item_collection_response_dict = microsoft_graph_list_item_collection_response_instance.to_dict()
# create an instance of MicrosoftGraphListItemCollectionResponse from a dict
microsoft_graph_list_item_collection_response_from_dict = MicrosoftGraphListItemCollectionResponse.from_dict(microsoft_graph_list_item_collection_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


