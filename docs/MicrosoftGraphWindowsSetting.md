# MicrosoftGraphWindowsSetting


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**payload_type** | **str** | The type of setting payloads contained in the instances navigation property. | [optional] 
**setting_type** | [**MicrosoftGraphWindowsSettingType**](MicrosoftGraphWindowsSettingType.md) |  | [optional] 
**windows_device_id** | **str** | A unique identifier for the device the setting might belong to if it is of the settingType backup. | [optional] 
**instances** | [**List[MicrosoftGraphWindowsSettingInstance]**](MicrosoftGraphWindowsSettingInstance.md) | A collection of setting values for a given windowsSetting. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_windows_setting import MicrosoftGraphWindowsSetting

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphWindowsSetting from a JSON string
microsoft_graph_windows_setting_instance = MicrosoftGraphWindowsSetting.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphWindowsSetting.to_json())

# convert the object into a dict
microsoft_graph_windows_setting_dict = microsoft_graph_windows_setting_instance.to_dict()
# create an instance of MicrosoftGraphWindowsSetting from a dict
microsoft_graph_windows_setting_from_dict = MicrosoftGraphWindowsSetting.from_dict(microsoft_graph_windows_setting_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


