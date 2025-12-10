# MicrosoftGraphWindowsHelloForBusinessAuthenticationMethod


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**created_date_time** | **datetime** | The date and time that this Windows Hello for Business key was registered. | [optional] 
**display_name** | **str** | The name of the device on which Windows Hello for Business is registered | [optional] 
**key_strength** | [**MicrosoftGraphAuthenticationMethodKeyStrength**](MicrosoftGraphAuthenticationMethodKeyStrength.md) |  | [optional] 
**device** | [**MicrosoftGraphDevice**](MicrosoftGraphDevice.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_windows_hello_for_business_authentication_method import MicrosoftGraphWindowsHelloForBusinessAuthenticationMethod

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphWindowsHelloForBusinessAuthenticationMethod from a JSON string
microsoft_graph_windows_hello_for_business_authentication_method_instance = MicrosoftGraphWindowsHelloForBusinessAuthenticationMethod.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphWindowsHelloForBusinessAuthenticationMethod.to_json())

# convert the object into a dict
microsoft_graph_windows_hello_for_business_authentication_method_dict = microsoft_graph_windows_hello_for_business_authentication_method_instance.to_dict()
# create an instance of MicrosoftGraphWindowsHelloForBusinessAuthenticationMethod from a dict
microsoft_graph_windows_hello_for_business_authentication_method_from_dict = MicrosoftGraphWindowsHelloForBusinessAuthenticationMethod.from_dict(microsoft_graph_windows_hello_for_business_authentication_method_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


