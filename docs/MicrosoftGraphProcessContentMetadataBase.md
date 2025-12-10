# MicrosoftGraphProcessContentMetadataBase


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**content** | **Dict[str, object]** |  | [optional] 
**correlation_id** | **str** | An identifier used to group multiple related content entries (for example, different parts of the same file upload, messages in a conversation). | [optional] 
**created_date_time** | **datetime** | Required. Timestamp indicating when the original content was created (for example, file creation time, message sent time). | [optional] 
**identifier** | **str** | Required. A unique identifier for this specific content entry within the context of the calling application or enforcement plane (for example, message ID, file path/URL). | [optional] 
**is_truncated** | **bool** | Required. Indicates if the provided content has been truncated from its original form (for example, due to size limits). | [optional] 
**length** | **float** | The length of the original content in bytes. | [optional] 
**modified_date_time** | **datetime** | Required. Timestamp indicating when the original content was last modified. For ephemeral content like messages, this might be the same as createdDateTime. | [optional] 
**name** | **str** | Required. A descriptive name for the content (for example, file name, web page title, &#39;Chat Message&#39;). | [optional] 
**sequence_number** | **float** | A sequence number indicating the order in which content was generated or should be processed, required when correlationId is used. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_process_content_metadata_base import MicrosoftGraphProcessContentMetadataBase

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphProcessContentMetadataBase from a JSON string
microsoft_graph_process_content_metadata_base_instance = MicrosoftGraphProcessContentMetadataBase.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphProcessContentMetadataBase.to_json())

# convert the object into a dict
microsoft_graph_process_content_metadata_base_dict = microsoft_graph_process_content_metadata_base_instance.to_dict()
# create an instance of MicrosoftGraphProcessContentMetadataBase from a dict
microsoft_graph_process_content_metadata_base_from_dict = MicrosoftGraphProcessContentMetadataBase.from_dict(microsoft_graph_process_content_metadata_base_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


