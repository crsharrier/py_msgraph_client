# MicrosoftGraphProcessContentRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**activity_metadata** | [**MicrosoftGraphActivityMetadata**](MicrosoftGraphActivityMetadata.md) |  | [optional] 
**content_entries** | [**List[MicrosoftGraphProcessContentMetadataBase]**](MicrosoftGraphProcessContentMetadataBase.md) | A collection of content entries to be processed. Each entry contains the content itself and its metadata. Use conversation metadata for content like prompts and responses and file metadata for files. Required. | [optional] 
**device_metadata** | [**MicrosoftGraphDeviceMetadata**](MicrosoftGraphDeviceMetadata.md) |  | [optional] 
**integrated_app_metadata** | [**MicrosoftGraphIntegratedApplicationMetadata**](MicrosoftGraphIntegratedApplicationMetadata.md) |  | [optional] 
**protected_app_metadata** | [**MicrosoftGraphProtectedApplicationMetadata**](MicrosoftGraphProtectedApplicationMetadata.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_process_content_request import MicrosoftGraphProcessContentRequest

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphProcessContentRequest from a JSON string
microsoft_graph_process_content_request_instance = MicrosoftGraphProcessContentRequest.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphProcessContentRequest.to_json())

# convert the object into a dict
microsoft_graph_process_content_request_dict = microsoft_graph_process_content_request_instance.to_dict()
# create an instance of MicrosoftGraphProcessContentRequest from a dict
microsoft_graph_process_content_request_from_dict = MicrosoftGraphProcessContentRequest.from_dict(microsoft_graph_process_content_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


