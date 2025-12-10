# MicrosoftGraphThumbnailSet


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**large** | [**MicrosoftGraphThumbnail**](MicrosoftGraphThumbnail.md) |  | [optional] 
**medium** | [**MicrosoftGraphThumbnail**](MicrosoftGraphThumbnail.md) |  | [optional] 
**small** | [**MicrosoftGraphThumbnail**](MicrosoftGraphThumbnail.md) |  | [optional] 
**source** | [**MicrosoftGraphThumbnail**](MicrosoftGraphThumbnail.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_thumbnail_set import MicrosoftGraphThumbnailSet

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphThumbnailSet from a JSON string
microsoft_graph_thumbnail_set_instance = MicrosoftGraphThumbnailSet.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphThumbnailSet.to_json())

# convert the object into a dict
microsoft_graph_thumbnail_set_dict = microsoft_graph_thumbnail_set_instance.to_dict()
# create an instance of MicrosoftGraphThumbnailSet from a dict
microsoft_graph_thumbnail_set_from_dict = MicrosoftGraphThumbnailSet.from_dict(microsoft_graph_thumbnail_set_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


