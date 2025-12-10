# MicrosoftGraphCloudClipboardItem


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**created_date_time** | **datetime** | Set by the server. DateTime in UTC when the object was created on the server. | [optional] 
**expiration_date_time** | **datetime** | Set by the server. DateTime in UTC when the object expires and after that the object is no longer available. The default and also maximum TTL is 12 hours after the creation, but it might change for performance optimization. | [optional] 
**last_modified_date_time** | **datetime** | Set by the server if not provided in the client&#39;s request. DateTime in UTC when the object was modified by the client. | [optional] 
**payloads** | [**List[MicrosoftGraphCloudClipboardItemPayload]**](MicrosoftGraphCloudClipboardItemPayload.md) | A cloudClipboardItem can have multiple cloudClipboardItemPayload objects in the payloads. A window can place more than one clipboard object on the clipboard. Each one represents the same information in a different clipboard format. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_cloud_clipboard_item import MicrosoftGraphCloudClipboardItem

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphCloudClipboardItem from a JSON string
microsoft_graph_cloud_clipboard_item_instance = MicrosoftGraphCloudClipboardItem.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphCloudClipboardItem.to_json())

# convert the object into a dict
microsoft_graph_cloud_clipboard_item_dict = microsoft_graph_cloud_clipboard_item_instance.to_dict()
# create an instance of MicrosoftGraphCloudClipboardItem from a dict
microsoft_graph_cloud_clipboard_item_from_dict = MicrosoftGraphCloudClipboardItem.from_dict(microsoft_graph_cloud_clipboard_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


