# MicrosoftGraphTemporaryAccessPassAuthenticationMethod


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**created_date_time** | **datetime** | The date and time when the Temporary Access Pass was created. | [optional] 
**is_usable** | **bool** | The state of the authentication method that indicates whether it&#39;s currently usable by the user. | [optional] 
**is_usable_once** | **bool** | Determines whether the pass is limited to a one-time use. If true, the pass can be used once; if false, the pass can be used multiple times within the Temporary Access Pass lifetime. | [optional] 
**lifetime_in_minutes** | **float** | The lifetime of the Temporary Access Pass in minutes starting at startDateTime. Must be between 10 and 43200 inclusive (equivalent to 30 days). | [optional] 
**method_usability_reason** | **str** | Details about the usability state (isUsable). Reasons can include: EnabledByPolicy, DisabledByPolicy, Expired, NotYetValid, OneTimeUsed. | [optional] 
**start_date_time** | **datetime** | The date and time when the Temporary Access Pass becomes available to use and when isUsable is true is enforced. | [optional] 
**temporary_access_pass** | **str** | The Temporary Access Pass used to authenticate. Returned only on creation of a new temporaryAccessPassAuthenticationMethod object; Hidden in subsequent read operations and returned as null with GET. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_temporary_access_pass_authentication_method import MicrosoftGraphTemporaryAccessPassAuthenticationMethod

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphTemporaryAccessPassAuthenticationMethod from a JSON string
microsoft_graph_temporary_access_pass_authentication_method_instance = MicrosoftGraphTemporaryAccessPassAuthenticationMethod.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphTemporaryAccessPassAuthenticationMethod.to_json())

# convert the object into a dict
microsoft_graph_temporary_access_pass_authentication_method_dict = microsoft_graph_temporary_access_pass_authentication_method_instance.to_dict()
# create an instance of MicrosoftGraphTemporaryAccessPassAuthenticationMethod from a dict
microsoft_graph_temporary_access_pass_authentication_method_from_dict = MicrosoftGraphTemporaryAccessPassAuthenticationMethod.from_dict(microsoft_graph_temporary_access_pass_authentication_method_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


