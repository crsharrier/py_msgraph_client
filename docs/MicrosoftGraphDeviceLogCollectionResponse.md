# MicrosoftGraphDeviceLogCollectionResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**enrolled_by_user** | **str** | The User Principal Name (UPN) of the user that enrolled the device. | [optional] 
**expiration_date_time_utc** | **datetime** | The DateTime of the expiration of the logs. | [optional] 
**initiated_by_user_principal_name** | **str** | The UPN for who initiated the request. | [optional] 
**managed_device_id** | **str** | Indicates Intune device unique identifier. | [optional] 
**received_date_time_utc** | **datetime** | The DateTime the request was received. | [optional] 
**requested_date_time_utc** | **datetime** | The DateTime of the request. | [optional] 
**size_in_kb** | **float** | The size of the logs in KB. Valid values -1.79769313486232E+308 to 1.79769313486232E+308 | [optional] 
**status** | [**MicrosoftGraphAppLogUploadState**](MicrosoftGraphAppLogUploadState.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_device_log_collection_response import MicrosoftGraphDeviceLogCollectionResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphDeviceLogCollectionResponse from a JSON string
microsoft_graph_device_log_collection_response_instance = MicrosoftGraphDeviceLogCollectionResponse.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphDeviceLogCollectionResponse.to_json())

# convert the object into a dict
microsoft_graph_device_log_collection_response_dict = microsoft_graph_device_log_collection_response_instance.to_dict()
# create an instance of MicrosoftGraphDeviceLogCollectionResponse from a dict
microsoft_graph_device_log_collection_response_from_dict = MicrosoftGraphDeviceLogCollectionResponse.from_dict(microsoft_graph_device_log_collection_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


