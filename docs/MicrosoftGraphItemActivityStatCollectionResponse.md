# MicrosoftGraphItemActivityStatCollectionResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**value** | [**List[MicrosoftGraphItemActivityStat]**](MicrosoftGraphItemActivityStat.md) |  | [optional] 
**odata_next_link** | **str** |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_item_activity_stat_collection_response import MicrosoftGraphItemActivityStatCollectionResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphItemActivityStatCollectionResponse from a JSON string
microsoft_graph_item_activity_stat_collection_response_instance = MicrosoftGraphItemActivityStatCollectionResponse.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphItemActivityStatCollectionResponse.to_json())

# convert the object into a dict
microsoft_graph_item_activity_stat_collection_response_dict = microsoft_graph_item_activity_stat_collection_response_instance.to_dict()
# create an instance of MicrosoftGraphItemActivityStatCollectionResponse from a dict
microsoft_graph_item_activity_stat_collection_response_from_dict = MicrosoftGraphItemActivityStatCollectionResponse.from_dict(microsoft_graph_item_activity_stat_collection_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


