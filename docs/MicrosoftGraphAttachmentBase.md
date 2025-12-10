# MicrosoftGraphAttachmentBase


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**content_type** | **str** | The MIME type. | [optional] 
**last_modified_date_time** | **datetime** | The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z. | [optional] 
**name** | **str** | The display name of the attachment. This doesn&#39;t need to be the actual file name. | [optional] 
**size** | **float** | The length of the attachment in bytes. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_attachment_base import MicrosoftGraphAttachmentBase

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphAttachmentBase from a JSON string
microsoft_graph_attachment_base_instance = MicrosoftGraphAttachmentBase.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphAttachmentBase.to_json())

# convert the object into a dict
microsoft_graph_attachment_base_dict = microsoft_graph_attachment_base_instance.to_dict()
# create an instance of MicrosoftGraphAttachmentBase from a dict
microsoft_graph_attachment_base_from_dict = MicrosoftGraphAttachmentBase.from_dict(microsoft_graph_attachment_base_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


