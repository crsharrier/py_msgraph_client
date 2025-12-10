# MicrosoftGraphCloudClipboardRoot


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**items** | [**List[MicrosoftGraphCloudClipboardItem]**](MicrosoftGraphCloudClipboardItem.md) | Represents a collection of Cloud Clipboard items. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_cloud_clipboard_root import MicrosoftGraphCloudClipboardRoot

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphCloudClipboardRoot from a JSON string
microsoft_graph_cloud_clipboard_root_instance = MicrosoftGraphCloudClipboardRoot.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphCloudClipboardRoot.to_json())

# convert the object into a dict
microsoft_graph_cloud_clipboard_root_dict = microsoft_graph_cloud_clipboard_root_instance.to_dict()
# create an instance of MicrosoftGraphCloudClipboardRoot from a dict
microsoft_graph_cloud_clipboard_root_from_dict = MicrosoftGraphCloudClipboardRoot.from_dict(microsoft_graph_cloud_clipboard_root_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


