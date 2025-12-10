# DriveItemCopyRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | [optional] 
**parent_reference** | [**MicrosoftGraphItemReference**](MicrosoftGraphItemReference.md) |  | [optional] 
**children_only** | **bool** |  | [optional] [default to False]
**include_all_version_history** | **bool** |  | [optional] [default to False]

## Example

```python
from msgraph_client.generated.models.drive_item_copy_request import DriveItemCopyRequest

# TODO update the JSON string below
json = "{}"
# create an instance of DriveItemCopyRequest from a JSON string
drive_item_copy_request_instance = DriveItemCopyRequest.from_json(json)
# print the JSON string representation of the object
print(DriveItemCopyRequest.to_json())

# convert the object into a dict
drive_item_copy_request_dict = drive_item_copy_request_instance.to_dict()
# create an instance of DriveItemCopyRequest from a dict
drive_item_copy_request_from_dict = DriveItemCopyRequest.from_dict(drive_item_copy_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


