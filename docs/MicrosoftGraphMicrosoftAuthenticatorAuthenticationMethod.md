# MicrosoftGraphMicrosoftAuthenticatorAuthenticationMethod


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**created_date_time** | **datetime** | The date and time that this app was registered. This property is null if the device isn&#39;t registered for passwordless Phone Sign-In. | [optional] 
**device_tag** | **str** | Tags containing app metadata. | [optional] 
**display_name** | **str** | The name of the device on which this app is registered. | [optional] 
**phone_app_version** | **str** | Numerical version of this instance of the Authenticator app. | [optional] 
**device** | [**MicrosoftGraphDevice**](MicrosoftGraphDevice.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_microsoft_authenticator_authentication_method import MicrosoftGraphMicrosoftAuthenticatorAuthenticationMethod

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphMicrosoftAuthenticatorAuthenticationMethod from a JSON string
microsoft_graph_microsoft_authenticator_authentication_method_instance = MicrosoftGraphMicrosoftAuthenticatorAuthenticationMethod.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphMicrosoftAuthenticatorAuthenticationMethod.to_json())

# convert the object into a dict
microsoft_graph_microsoft_authenticator_authentication_method_dict = microsoft_graph_microsoft_authenticator_authentication_method_instance.to_dict()
# create an instance of MicrosoftGraphMicrosoftAuthenticatorAuthenticationMethod from a dict
microsoft_graph_microsoft_authenticator_authentication_method_from_dict = MicrosoftGraphMicrosoftAuthenticatorAuthenticationMethod.from_dict(microsoft_graph_microsoft_authenticator_authentication_method_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


