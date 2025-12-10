# MicrosoftGraphPasswordProfile


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**force_change_password_next_sign_in** | **bool** | true if the user must change their password on the next sign-in; otherwise false. | [optional] 
**force_change_password_next_sign_in_with_mfa** | **bool** | If true, at next sign-in, the user must perform a multifactor authentication (MFA) before being forced to change their password. The behavior is identical to forceChangePasswordNextSignIn except that the user is required to first perform a multifactor authentication before password change. After a password change, this property will be automatically reset to false. If not set, default is false. | [optional] 
**password** | **str** | The password for the user. This property is required when a user is created. It can be updated, but the user will be required to change the password on the next sign-in. The password must satisfy minimum requirements as specified by the user&#39;s passwordPolicies property. By default, a strong password is required. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_password_profile import MicrosoftGraphPasswordProfile

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphPasswordProfile from a JSON string
microsoft_graph_password_profile_instance = MicrosoftGraphPasswordProfile.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphPasswordProfile.to_json())

# convert the object into a dict
microsoft_graph_password_profile_dict = microsoft_graph_password_profile_instance.to_dict()
# create an instance of MicrosoftGraphPasswordProfile from a dict
microsoft_graph_password_profile_from_dict = MicrosoftGraphPasswordProfile.from_dict(microsoft_graph_password_profile_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


