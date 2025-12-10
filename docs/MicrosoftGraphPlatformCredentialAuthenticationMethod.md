# MicrosoftGraphPlatformCredentialAuthenticationMethod


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**created_date_time** | **datetime** | The date and time that this Platform Credential Key was registered. | [optional] 
**display_name** | **str** | The name of the device on which Platform Credential is registered. | [optional] 
**key_strength** | [**MicrosoftGraphAuthenticationMethodKeyStrength**](MicrosoftGraphAuthenticationMethodKeyStrength.md) |  | [optional] 
**platform** | [**MicrosoftGraphAuthenticationMethodPlatform**](MicrosoftGraphAuthenticationMethodPlatform.md) |  | [optional] 
**device** | [**MicrosoftGraphDevice**](MicrosoftGraphDevice.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_platform_credential_authentication_method import MicrosoftGraphPlatformCredentialAuthenticationMethod

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphPlatformCredentialAuthenticationMethod from a JSON string
microsoft_graph_platform_credential_authentication_method_instance = MicrosoftGraphPlatformCredentialAuthenticationMethod.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphPlatformCredentialAuthenticationMethod.to_json())

# convert the object into a dict
microsoft_graph_platform_credential_authentication_method_dict = microsoft_graph_platform_credential_authentication_method_instance.to_dict()
# create an instance of MicrosoftGraphPlatformCredentialAuthenticationMethod from a dict
microsoft_graph_platform_credential_authentication_method_from_dict = MicrosoftGraphPlatformCredentialAuthenticationMethod.from_dict(microsoft_graph_platform_credential_authentication_method_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


