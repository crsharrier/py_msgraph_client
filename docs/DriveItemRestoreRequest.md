# DriveItemRestoreRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**parent_reference** | [**MicrosoftGraphItemReference**](MicrosoftGraphItemReference.md) |  | [optional] 
**name** | **str** |  | [optional] 

## Example

```python
from msgraph_client.generated.models.drive_item_restore_request import DriveItemRestoreRequest

# TODO update the JSON string below
json = "{}"
# create an instance of DriveItemRestoreRequest from a JSON string
drive_item_restore_request_instance = DriveItemRestoreRequest.from_json(json)
# print the JSON string representation of the object
print(DriveItemRestoreRequest.to_json())

# convert the object into a dict
drive_item_restore_request_dict = drive_item_restore_request_instance.to_dict()
# create an instance of DriveItemRestoreRequest from a dict
drive_item_restore_request_from_dict = DriveItemRestoreRequest.from_dict(drive_item_restore_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


