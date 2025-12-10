# MicrosoftGraphPhoneAuthenticationMethod


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**phone_number** | **str** | The phone number to text or call for authentication. Phone numbers use the format +{country code} {number}x{extension}, with extension optional. For example, +1 5555551234 or +1 5555551234x123 are valid. Numbers are rejected when creating or updating if they don&#39;t match the required format. | [optional] 
**phone_type** | [**MicrosoftGraphAuthenticationPhoneType**](MicrosoftGraphAuthenticationPhoneType.md) |  | [optional] 
**sms_sign_in_state** | [**MicrosoftGraphAuthenticationMethodSignInState**](MicrosoftGraphAuthenticationMethodSignInState.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_phone_authentication_method import MicrosoftGraphPhoneAuthenticationMethod

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphPhoneAuthenticationMethod from a JSON string
microsoft_graph_phone_authentication_method_instance = MicrosoftGraphPhoneAuthenticationMethod.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphPhoneAuthenticationMethod.to_json())

# convert the object into a dict
microsoft_graph_phone_authentication_method_dict = microsoft_graph_phone_authentication_method_instance.to_dict()
# create an instance of MicrosoftGraphPhoneAuthenticationMethod from a dict
microsoft_graph_phone_authentication_method_from_dict = MicrosoftGraphPhoneAuthenticationMethod.from_dict(microsoft_graph_phone_authentication_method_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


