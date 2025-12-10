# MicrosoftGraphDeviceCategory


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**description** | **str** | Optional description for the device category. | [optional] 
**display_name** | **str** | Display name for the device category. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_device_category import MicrosoftGraphDeviceCategory

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphDeviceCategory from a JSON string
microsoft_graph_device_category_instance = MicrosoftGraphDeviceCategory.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphDeviceCategory.to_json())

# convert the object into a dict
microsoft_graph_device_category_dict = microsoft_graph_device_category_instance.to_dict()
# create an instance of MicrosoftGraphDeviceCategory from a dict
microsoft_graph_device_category_from_dict = MicrosoftGraphDeviceCategory.from_dict(microsoft_graph_device_category_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


