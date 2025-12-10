# MicrosoftGraphUploadSession


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**expiration_date_time** | **datetime** | The date and time in UTC that the upload session expires. The complete file must be uploaded before this expiration time is reached. Each fragment uploaded during the session extends the expiration time. | [optional] 
**next_expected_ranges** | **List[Optional[str]]** | A collection of byte ranges that the server is missing for the file. These ranges are zero indexed and of the format &#39;start-end&#39; (for example &#39;0-26&#39; to indicate the first 27 bytes of the file). When uploading files as Outlook attachments, instead of a collection of ranges, this property always indicates a single value &#39;{start}&#39;, the location in the file where the next upload should begin. | [optional] 
**upload_url** | **str** | The URL endpoint that accepts PUT requests for byte ranges of the file. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_upload_session import MicrosoftGraphUploadSession

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphUploadSession from a JSON string
microsoft_graph_upload_session_instance = MicrosoftGraphUploadSession.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphUploadSession.to_json())

# convert the object into a dict
microsoft_graph_upload_session_dict = microsoft_graph_upload_session_instance.to_dict()
# create an instance of MicrosoftGraphUploadSession from a dict
microsoft_graph_upload_session_from_dict = MicrosoftGraphUploadSession.from_dict(microsoft_graph_upload_session_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


