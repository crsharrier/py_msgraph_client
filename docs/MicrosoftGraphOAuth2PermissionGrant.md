# MicrosoftGraphOAuth2PermissionGrant


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**client_id** | **str** | The object id (not appId) of the client service principal for the application that&#39;s authorized to act on behalf of a signed-in user when accessing an API. Required. Supports $filter (eq only). | [optional] 
**consent_type** | **str** | Indicates if authorization is granted for the client application to impersonate all users or only a specific user. AllPrincipals indicates authorization to impersonate all users. Principal indicates authorization to impersonate a specific user. Consent on behalf of all users can be granted by an administrator. Nonadmin users might be authorized to consent on behalf of themselves in some cases, for some delegated permissions. Required. Supports $filter (eq only). | [optional] 
**principal_id** | **str** | The id of the user on behalf of whom the client is authorized to access the resource, when consentType is Principal. If consentType is AllPrincipals this value is null. Required when consentType is Principal. Supports $filter (eq only). | [optional] 
**resource_id** | **str** | The id of the resource service principal to which access is authorized. This identifies the API that the client is authorized to attempt to call on behalf of a signed-in user. Supports $filter (eq only). | [optional] 
**scope** | **str** | A space-separated list of the claim values for delegated permissions that should be included in access tokens for the resource application (the API). For example, openid User.Read GroupMember.Read.All. Each claim value should match the value field of one of the delegated permissions defined by the API, listed in the oauth2PermissionScopes property of the resource service principal. Must not exceed 3,850 characters in length. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_o_auth2_permission_grant import MicrosoftGraphOAuth2PermissionGrant

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphOAuth2PermissionGrant from a JSON string
microsoft_graph_o_auth2_permission_grant_instance = MicrosoftGraphOAuth2PermissionGrant.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphOAuth2PermissionGrant.to_json())

# convert the object into a dict
microsoft_graph_o_auth2_permission_grant_dict = microsoft_graph_o_auth2_permission_grant_instance.to_dict()
# create an instance of MicrosoftGraphOAuth2PermissionGrant from a dict
microsoft_graph_o_auth2_permission_grant_from_dict = MicrosoftGraphOAuth2PermissionGrant.from_dict(microsoft_graph_o_auth2_permission_grant_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


