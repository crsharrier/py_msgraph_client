# MicrosoftGraphWindowsSettingInstance


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**created_date_time** | **datetime** | Set by the server. Represents the dateTime in UTC when the object was created on the server. | [optional] 
**expiration_date_time** | **datetime** | Set by the server. The object expires at the specified dateTime in UTC, making it unavailable after that time. | [optional] 
**last_modified_date_time** | **datetime** | Set by the server if not provided in the request from the Windows client device. Refers to the user&#39;s Windows device that modified the object at the specified dateTime in UTC. | [optional] 
**payload** | **str** | Base64-encoded JSON setting value. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_windows_setting_instance import MicrosoftGraphWindowsSettingInstance

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphWindowsSettingInstance from a JSON string
microsoft_graph_windows_setting_instance_instance = MicrosoftGraphWindowsSettingInstance.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphWindowsSettingInstance.to_json())

# convert the object into a dict
microsoft_graph_windows_setting_instance_dict = microsoft_graph_windows_setting_instance_instance.to_dict()
# create an instance of MicrosoftGraphWindowsSettingInstance from a dict
microsoft_graph_windows_setting_instance_from_dict = MicrosoftGraphWindowsSettingInstance.from_dict(microsoft_graph_windows_setting_instance_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


