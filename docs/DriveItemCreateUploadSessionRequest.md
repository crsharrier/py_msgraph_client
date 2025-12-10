# DriveItemCreateUploadSessionRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**item** | [**MicrosoftGraphDriveItemUploadableProperties**](MicrosoftGraphDriveItemUploadableProperties.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.drive_item_create_upload_session_request import DriveItemCreateUploadSessionRequest

# TODO update the JSON string below
json = "{}"
# create an instance of DriveItemCreateUploadSessionRequest from a JSON string
drive_item_create_upload_session_request_instance = DriveItemCreateUploadSessionRequest.from_json(json)
# print the JSON string representation of the object
print(DriveItemCreateUploadSessionRequest.to_json())

# convert the object into a dict
drive_item_create_upload_session_request_dict = drive_item_create_upload_session_request_instance.to_dict()
# create an instance of DriveItemCreateUploadSessionRequest from a dict
drive_item_create_upload_session_request_from_dict = DriveItemCreateUploadSessionRequest.from_dict(drive_item_create_upload_session_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


