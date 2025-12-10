# MicrosoftGraphCloudClipboardItemPayload


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**content** | **str** | The formatName version of the value of a cloud clipboard encoded in base64. | [optional] 
**format_name** | **str** | For a list of possible values see formatName values. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_cloud_clipboard_item_payload import MicrosoftGraphCloudClipboardItemPayload

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphCloudClipboardItemPayload from a JSON string
microsoft_graph_cloud_clipboard_item_payload_instance = MicrosoftGraphCloudClipboardItemPayload.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphCloudClipboardItemPayload.to_json())

# convert the object into a dict
microsoft_graph_cloud_clipboard_item_payload_dict = microsoft_graph_cloud_clipboard_item_payload_instance.to_dict()
# create an instance of MicrosoftGraphCloudClipboardItemPayload from a dict
microsoft_graph_cloud_clipboard_item_payload_from_dict = MicrosoftGraphCloudClipboardItemPayload.from_dict(microsoft_graph_cloud_clipboard_item_payload_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


