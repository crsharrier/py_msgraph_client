# MicrosoftGraphMediaSource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**content_category** | [**MicrosoftGraphMediaSourceContentCategory**](MicrosoftGraphMediaSourceContentCategory.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_media_source import MicrosoftGraphMediaSource

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphMediaSource from a JSON string
microsoft_graph_media_source_instance = MicrosoftGraphMediaSource.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphMediaSource.to_json())

# convert the object into a dict
microsoft_graph_media_source_dict = microsoft_graph_media_source_instance.to_dict()
# create an instance of MicrosoftGraphMediaSource from a dict
microsoft_graph_media_source_from_dict = MicrosoftGraphMediaSource.from_dict(microsoft_graph_media_source_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


