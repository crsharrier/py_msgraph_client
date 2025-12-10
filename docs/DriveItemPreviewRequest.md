# DriveItemPreviewRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**page** | **str** |  | [optional] 
**zoom** | **float** |  | [optional] 

## Example

```python
from msgraph_client.generated.models.drive_item_preview_request import DriveItemPreviewRequest

# TODO update the JSON string below
json = "{}"
# create an instance of DriveItemPreviewRequest from a JSON string
drive_item_preview_request_instance = DriveItemPreviewRequest.from_json(json)
# print the JSON string representation of the object
print(DriveItemPreviewRequest.to_json())

# convert the object into a dict
drive_item_preview_request_dict = drive_item_preview_request_instance.to_dict()
# create an instance of DriveItemPreviewRequest from a dict
drive_item_preview_request_from_dict = DriveItemPreviewRequest.from_dict(drive_item_preview_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


