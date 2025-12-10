# MicrosoftGraphAuthentication


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**email_methods** | [**List[MicrosoftGraphEmailAuthenticationMethod]**](MicrosoftGraphEmailAuthenticationMethod.md) | The email address registered to a user for authentication. | [optional] 
**fido2_methods** | [**List[MicrosoftGraphFido2AuthenticationMethod]**](MicrosoftGraphFido2AuthenticationMethod.md) | Represents the FIDO2 security keys registered to a user for authentication. | [optional] 
**methods** | [**List[MicrosoftGraphAuthenticationMethod]**](MicrosoftGraphAuthenticationMethod.md) | Represents all authentication methods registered to a user. | [optional] 
**microsoft_authenticator_methods** | [**List[MicrosoftGraphMicrosoftAuthenticatorAuthenticationMethod]**](MicrosoftGraphMicrosoftAuthenticatorAuthenticationMethod.md) | The details of the Microsoft Authenticator app registered to a user for authentication. | [optional] 
**operations** | [**List[MicrosoftGraphLongRunningOperation]**](MicrosoftGraphLongRunningOperation.md) | Represents the status of a long-running operation, such as a password reset operation. | [optional] 
**password_methods** | [**List[MicrosoftGraphPasswordAuthenticationMethod]**](MicrosoftGraphPasswordAuthenticationMethod.md) | Represents the password registered to a user for authentication. For security, the password itself is never returned in the object, but action can be taken to reset a password. | [optional] 
**phone_methods** | [**List[MicrosoftGraphPhoneAuthenticationMethod]**](MicrosoftGraphPhoneAuthenticationMethod.md) | The phone numbers registered to a user for authentication. | [optional] 
**platform_credential_methods** | [**List[MicrosoftGraphPlatformCredentialAuthenticationMethod]**](MicrosoftGraphPlatformCredentialAuthenticationMethod.md) | Represents a platform credential instance registered to a user on Mac OS. | [optional] 
**software_oath_methods** | [**List[MicrosoftGraphSoftwareOathAuthenticationMethod]**](MicrosoftGraphSoftwareOathAuthenticationMethod.md) | The software OATH time-based one-time password (TOTP) applications registered to a user for authentication. | [optional] 
**temporary_access_pass_methods** | [**List[MicrosoftGraphTemporaryAccessPassAuthenticationMethod]**](MicrosoftGraphTemporaryAccessPassAuthenticationMethod.md) | Represents a Temporary Access Pass registered to a user for authentication through time-limited passcodes. | [optional] 
**windows_hello_for_business_methods** | [**List[MicrosoftGraphWindowsHelloForBusinessAuthenticationMethod]**](MicrosoftGraphWindowsHelloForBusinessAuthenticationMethod.md) | Represents the Windows Hello for Business authentication method registered to a user for authentication. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_authentication import MicrosoftGraphAuthentication

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphAuthentication from a JSON string
microsoft_graph_authentication_instance = MicrosoftGraphAuthentication.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphAuthentication.to_json())

# convert the object into a dict
microsoft_graph_authentication_dict = microsoft_graph_authentication_instance.to_dict()
# create an instance of MicrosoftGraphAuthentication from a dict
microsoft_graph_authentication_from_dict = MicrosoftGraphAuthentication.from_dict(microsoft_graph_authentication_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


