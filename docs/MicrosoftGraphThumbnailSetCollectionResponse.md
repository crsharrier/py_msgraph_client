# MicrosoftGraphThumbnailSetCollectionResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**value** | [**List[MicrosoftGraphThumbnailSet]**](MicrosoftGraphThumbnailSet.md) |  | [optional] 
**odata_next_link** | **str** |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_thumbnail_set_collection_response import MicrosoftGraphThumbnailSetCollectionResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphThumbnailSetCollectionResponse from a JSON string
microsoft_graph_thumbnail_set_collection_response_instance = MicrosoftGraphThumbnailSetCollectionResponse.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphThumbnailSetCollectionResponse.to_json())

# convert the object into a dict
microsoft_graph_thumbnail_set_collection_response_dict = microsoft_graph_thumbnail_set_collection_response_instance.to_dict()
# create an instance of MicrosoftGraphThumbnailSetCollectionResponse from a dict
microsoft_graph_thumbnail_set_collection_response_from_dict = MicrosoftGraphThumbnailSetCollectionResponse.from_dict(microsoft_graph_thumbnail_set_collection_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


