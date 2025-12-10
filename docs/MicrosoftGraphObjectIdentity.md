# MicrosoftGraphObjectIdentity


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**issuer** | **str** | Specifies the issuer of the identity, for example facebook.com. 512 character limit. For local accounts (where signInType isn&#39;t federated), this property is the local default domain name for the tenant, for example contoso.com.  For guests from other Microsoft Entra organizations, this is the domain of the federated organization, for example contoso.com. For more information about filtering behavior for this property, see Filtering on the identities property of a user. | [optional] 
**issuer_assigned_id** | **str** | Specifies the unique identifier assigned to the user by the issuer. 64 character limit. The combination of issuer and issuerAssignedId must be unique within the organization. Represents the sign-in name for the user, when signInType is set to emailAddress or userName (also known as local accounts).When signInType is set to: emailAddress (or a custom string that starts with emailAddress like emailAddress1), issuerAssignedId must be a valid email addressuserName, issuerAssignedId must begin with an alphabetical character or number, and can only contain alphanumeric characters and the following symbols: - or _  For more information about filtering behavior for this property, see Filtering on the identities property of a user. | [optional] 
**sign_in_type** | **str** | Specifies the user sign-in types in your directory, such as emailAddress, userName, federated, or userPrincipalName. federated represents a unique identifier for a user from an issuer that can be in any format chosen by the issuer. Setting or updating a userPrincipalName identity updates the value of the userPrincipalName property on the user object. The validations performed on the userPrincipalName property on the user object, for example, verified domains and acceptable characters, are performed when setting or updating a userPrincipalName identity. Extra validation is enforced on issuerAssignedId when the sign-in type is set to emailAddress or userName. This property can also be set to any custom string.  For more information about filtering behavior for this property, see Filtering on the identities property of a user. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_object_identity import MicrosoftGraphObjectIdentity

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphObjectIdentity from a JSON string
microsoft_graph_object_identity_instance = MicrosoftGraphObjectIdentity.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphObjectIdentity.to_json())

# convert the object into a dict
microsoft_graph_object_identity_dict = microsoft_graph_object_identity_instance.to_dict()
# create an instance of MicrosoftGraphObjectIdentity from a dict
microsoft_graph_object_identity_from_dict = MicrosoftGraphObjectIdentity.from_dict(microsoft_graph_object_identity_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


