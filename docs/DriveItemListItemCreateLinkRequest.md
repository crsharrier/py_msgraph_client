# DriveItemListItemCreateLinkRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** |  | [optional] 
**scope** | **str** |  | [optional] 
**expiration_date_time** | **datetime** |  | [optional] 
**password** | **str** |  | [optional] 
**message** | **str** |  | [optional] 
**recipients** | [**List[MicrosoftGraphDriveRecipient]**](MicrosoftGraphDriveRecipient.md) |  | [optional] 
**retain_inherited_permissions** | **bool** |  | [optional] [default to False]
**send_notification** | **bool** |  | [optional] [default to False]

## Example

```python
from msgraph_client.generated.models.drive_item_list_item_create_link_request import DriveItemListItemCreateLinkRequest

# TODO update the JSON string below
json = "{}"
# create an instance of DriveItemListItemCreateLinkRequest from a JSON string
drive_item_list_item_create_link_request_instance = DriveItemListItemCreateLinkRequest.from_json(json)
# print the JSON string representation of the object
print(DriveItemListItemCreateLinkRequest.to_json())

# convert the object into a dict
drive_item_list_item_create_link_request_dict = drive_item_list_item_create_link_request_instance.to_dict()
# create an instance of DriveItemListItemCreateLinkRequest from a dict
drive_item_list_item_create_link_request_from_dict = DriveItemListItemCreateLinkRequest.from_dict(drive_item_list_item_create_link_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


