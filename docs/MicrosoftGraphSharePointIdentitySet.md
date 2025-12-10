# MicrosoftGraphSharePointIdentitySet


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**application** | [**MicrosoftGraphIdentity**](MicrosoftGraphIdentity.md) |  | [optional] 
**device** | [**MicrosoftGraphIdentity**](MicrosoftGraphIdentity.md) |  | [optional] 
**user** | [**MicrosoftGraphIdentity**](MicrosoftGraphIdentity.md) |  | [optional] 
**group** | [**MicrosoftGraphIdentity**](MicrosoftGraphIdentity.md) |  | [optional] 
**site_group** | [**MicrosoftGraphSharePointIdentity**](MicrosoftGraphSharePointIdentity.md) |  | [optional] 
**site_user** | [**MicrosoftGraphSharePointIdentity**](MicrosoftGraphSharePointIdentity.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_share_point_identity_set import MicrosoftGraphSharePointIdentitySet

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphSharePointIdentitySet from a JSON string
microsoft_graph_share_point_identity_set_instance = MicrosoftGraphSharePointIdentitySet.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphSharePointIdentitySet.to_json())

# convert the object into a dict
microsoft_graph_share_point_identity_set_dict = microsoft_graph_share_point_identity_set_instance.to_dict()
# create an instance of MicrosoftGraphSharePointIdentitySet from a dict
microsoft_graph_share_point_identity_set_from_dict = MicrosoftGraphSharePointIdentitySet.from_dict(microsoft_graph_share_point_identity_set_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


