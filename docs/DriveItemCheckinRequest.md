# DriveItemCheckinRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**check_in_as** | **str** |  | [optional] 
**comment** | **str** |  | [optional] 

## Example

```python
from msgraph_client.generated.models.drive_item_checkin_request import DriveItemCheckinRequest

# TODO update the JSON string below
json = "{}"
# create an instance of DriveItemCheckinRequest from a JSON string
drive_item_checkin_request_instance = DriveItemCheckinRequest.from_json(json)
# print the JSON string representation of the object
print(DriveItemCheckinRequest.to_json())

# convert the object into a dict
drive_item_checkin_request_dict = drive_item_checkin_request_instance.to_dict()
# create an instance of DriveItemCheckinRequest from a dict
drive_item_checkin_request_from_dict = DriveItemCheckinRequest.from_dict(drive_item_checkin_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


