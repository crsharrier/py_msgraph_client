# DriveItemValidatePermissionRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**challenge_token** | **str** |  | [optional] 
**password** | **str** |  | [optional] 

## Example

```python
from msgraph_client.generated.models.drive_item_validate_permission_request import DriveItemValidatePermissionRequest

# TODO update the JSON string below
json = "{}"
# create an instance of DriveItemValidatePermissionRequest from a JSON string
drive_item_validate_permission_request_instance = DriveItemValidatePermissionRequest.from_json(json)
# print the JSON string representation of the object
print(DriveItemValidatePermissionRequest.to_json())

# convert the object into a dict
drive_item_validate_permission_request_dict = drive_item_validate_permission_request_instance.to_dict()
# create an instance of DriveItemValidatePermissionRequest from a dict
drive_item_validate_permission_request_from_dict = DriveItemValidatePermissionRequest.from_dict(drive_item_validate_permission_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


