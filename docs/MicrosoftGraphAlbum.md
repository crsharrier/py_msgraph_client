# MicrosoftGraphAlbum


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cover_image_item_id** | **str** | Unique identifier of the driveItem that is the cover of the album. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_album import MicrosoftGraphAlbum

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphAlbum from a JSON string
microsoft_graph_album_instance = MicrosoftGraphAlbum.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphAlbum.to_json())

# convert the object into a dict
microsoft_graph_album_dict = microsoft_graph_album_instance.to_dict()
# create an instance of MicrosoftGraphAlbum from a dict
microsoft_graph_album_from_dict = MicrosoftGraphAlbum.from_dict(microsoft_graph_album_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


