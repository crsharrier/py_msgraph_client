# MicrosoftGraphAttachmentSession


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**content** | **str** | The content streams that are uploaded. | [optional] 
**expiration_date_time** | **datetime** | The date and time in UTC when the upload session will expire. The complete file must be uploaded before this expiration time is reached. | [optional] 
**next_expected_ranges** | **List[Optional[str]]** | Indicates a single value {start} that represents the location in the file where the next upload should begin. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_attachment_session import MicrosoftGraphAttachmentSession

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphAttachmentSession from a JSON string
microsoft_graph_attachment_session_instance = MicrosoftGraphAttachmentSession.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphAttachmentSession.to_json())

# convert the object into a dict
microsoft_graph_attachment_session_dict = microsoft_graph_attachment_session_instance.to_dict()
# create an instance of MicrosoftGraphAttachmentSession from a dict
microsoft_graph_attachment_session_from_dict = MicrosoftGraphAttachmentSession.from_dict(microsoft_graph_attachment_session_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


