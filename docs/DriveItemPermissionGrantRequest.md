# DriveItemPermissionGrantRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**roles** | **List[Optional[str]]** |  | [optional] 
**recipients** | [**List[MicrosoftGraphDriveRecipient]**](MicrosoftGraphDriveRecipient.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.drive_item_permission_grant_request import DriveItemPermissionGrantRequest

# TODO update the JSON string below
json = "{}"
# create an instance of DriveItemPermissionGrantRequest from a JSON string
drive_item_permission_grant_request_instance = DriveItemPermissionGrantRequest.from_json(json)
# print the JSON string representation of the object
print(DriveItemPermissionGrantRequest.to_json())

# convert the object into a dict
drive_item_permission_grant_request_dict = drive_item_permission_grant_request_instance.to_dict()
# create an instance of DriveItemPermissionGrantRequest from a dict
drive_item_permission_grant_request_from_dict = DriveItemPermissionGrantRequest.from_dict(drive_item_permission_grant_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


