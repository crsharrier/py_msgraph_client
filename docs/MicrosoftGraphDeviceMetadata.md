# MicrosoftGraphDeviceMetadata


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**device_type** | **str** | Optional. The general type of the device (for example, &#39;Managed&#39;, &#39;Unmanaged&#39;). | [optional] 
**ip_address** | **str** | The Internet Protocol (IP) address of the device. | [optional] 
**operating_system_specifications** | [**MicrosoftGraphOperatingSystemSpecifications**](MicrosoftGraphOperatingSystemSpecifications.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_device_metadata import MicrosoftGraphDeviceMetadata

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphDeviceMetadata from a JSON string
microsoft_graph_device_metadata_instance = MicrosoftGraphDeviceMetadata.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphDeviceMetadata.to_json())

# convert the object into a dict
microsoft_graph_device_metadata_dict = microsoft_graph_device_metadata_instance.to_dict()
# create an instance of MicrosoftGraphDeviceMetadata from a dict
microsoft_graph_device_metadata_from_dict = MicrosoftGraphDeviceMetadata.from_dict(microsoft_graph_device_metadata_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


