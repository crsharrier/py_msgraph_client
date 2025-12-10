# MicrosoftGraphFido2AuthenticationMethod


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**aa_guid** | **str** | Authenticator Attestation GUID, an identifier that indicates the type (e.g. make and model) of the authenticator. | [optional] 
**attestation_certificates** | **List[Optional[str]]** | The attestation certificate(s) attached to this security key. | [optional] 
**attestation_level** | [**MicrosoftGraphAttestationLevel**](MicrosoftGraphAttestationLevel.md) |  | [optional] 
**created_date_time** | **datetime** | The timestamp when this key was registered to the user. | [optional] 
**display_name** | **str** | The display name of the key as given by the user. | [optional] 
**model** | **str** | The manufacturer-assigned model of the FIDO2 security key. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_fido2_authentication_method import MicrosoftGraphFido2AuthenticationMethod

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphFido2AuthenticationMethod from a JSON string
microsoft_graph_fido2_authentication_method_instance = MicrosoftGraphFido2AuthenticationMethod.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphFido2AuthenticationMethod.to_json())

# convert the object into a dict
microsoft_graph_fido2_authentication_method_dict = microsoft_graph_fido2_authentication_method_instance.to_dict()
# create an instance of MicrosoftGraphFido2AuthenticationMethod from a dict
microsoft_graph_fido2_authentication_method_from_dict = MicrosoftGraphFido2AuthenticationMethod.from_dict(microsoft_graph_fido2_authentication_method_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


