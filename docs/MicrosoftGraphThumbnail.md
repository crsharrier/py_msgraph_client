# MicrosoftGraphThumbnail


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**content** | **str** | The content stream for the thumbnail. | [optional] 
**height** | **float** | The height of the thumbnail, in pixels. | [optional] 
**source_item_id** | **str** | The unique identifier of the item that provided the thumbnail. This is only available when a folder thumbnail is requested. | [optional] 
**url** | **str** | The URL used to fetch the thumbnail content. | [optional] 
**width** | **float** | The width of the thumbnail, in pixels. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_thumbnail import MicrosoftGraphThumbnail

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphThumbnail from a JSON string
microsoft_graph_thumbnail_instance = MicrosoftGraphThumbnail.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphThumbnail.to_json())

# convert the object into a dict
microsoft_graph_thumbnail_dict = microsoft_graph_thumbnail_instance.to_dict()
# create an instance of MicrosoftGraphThumbnail from a dict
microsoft_graph_thumbnail_from_dict = MicrosoftGraphThumbnail.from_dict(microsoft_graph_thumbnail_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


