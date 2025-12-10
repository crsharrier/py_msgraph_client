# DriveItemInviteRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**require_sign_in** | **bool** |  | [optional] [default to False]
**roles** | **List[Optional[str]]** |  | [optional] 
**send_invitation** | **bool** |  | [optional] [default to False]
**message** | **str** |  | [optional] 
**recipients** | [**List[MicrosoftGraphDriveRecipient]**](MicrosoftGraphDriveRecipient.md) |  | [optional] 
**retain_inherited_permissions** | **bool** |  | [optional] [default to False]
**expiration_date_time** | **str** |  | [optional] 
**password** | **str** |  | [optional] 

## Example

```python
from msgraph_client.generated.models.drive_item_invite_request import DriveItemInviteRequest

# TODO update the JSON string below
json = "{}"
# create an instance of DriveItemInviteRequest from a JSON string
drive_item_invite_request_instance = DriveItemInviteRequest.from_json(json)
# print the JSON string representation of the object
print(DriveItemInviteRequest.to_json())

# convert the object into a dict
drive_item_invite_request_dict = drive_item_invite_request_instance.to_dict()
# create an instance of DriveItemInviteRequest from a dict
drive_item_invite_request_from_dict = DriveItemInviteRequest.from_dict(drive_item_invite_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


