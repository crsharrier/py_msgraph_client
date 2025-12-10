# DriveListContentTypeCopyToDefaultContentLocationRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source_file** | [**MicrosoftGraphItemReference**](MicrosoftGraphItemReference.md) |  | [optional] 
**destination_file_name** | **str** |  | [optional] 

## Example

```python
from msgraph_client.generated.models.drive_list_content_type_copy_to_default_content_location_request import DriveListContentTypeCopyToDefaultContentLocationRequest

# TODO update the JSON string below
json = "{}"
# create an instance of DriveListContentTypeCopyToDefaultContentLocationRequest from a JSON string
drive_list_content_type_copy_to_default_content_location_request_instance = DriveListContentTypeCopyToDefaultContentLocationRequest.from_json(json)
# print the JSON string representation of the object
print(DriveListContentTypeCopyToDefaultContentLocationRequest.to_json())

# convert the object into a dict
drive_list_content_type_copy_to_default_content_location_request_dict = drive_list_content_type_copy_to_default_content_location_request_instance.to_dict()
# create an instance of DriveListContentTypeCopyToDefaultContentLocationRequest from a dict
drive_list_content_type_copy_to_default_content_location_request_from_dict = DriveListContentTypeCopyToDefaultContentLocationRequest.from_dict(drive_list_content_type_copy_to_default_content_location_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


