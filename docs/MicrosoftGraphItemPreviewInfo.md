# MicrosoftGraphItemPreviewInfo


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**get_url** | **str** |  | [optional] 
**post_parameters** | **str** |  | [optional] 
**post_url** | **str** |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_item_preview_info import MicrosoftGraphItemPreviewInfo

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphItemPreviewInfo from a JSON string
microsoft_graph_item_preview_info_instance = MicrosoftGraphItemPreviewInfo.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphItemPreviewInfo.to_json())

# convert the object into a dict
microsoft_graph_item_preview_info_dict = microsoft_graph_item_preview_info_instance.to_dict()
# create an instance of MicrosoftGraphItemPreviewInfo from a dict
microsoft_graph_item_preview_info_from_dict = MicrosoftGraphItemPreviewInfo.from_dict(microsoft_graph_item_preview_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


