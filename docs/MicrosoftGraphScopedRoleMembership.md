# MicrosoftGraphScopedRoleMembership


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**administrative_unit_id** | **str** | Unique identifier for the administrative unit that the directory role is scoped to | [optional] 
**role_id** | **str** | Unique identifier for the directory role that the member is in. | [optional] 
**role_member_info** | [**MicrosoftGraphIdentity**](MicrosoftGraphIdentity.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_scoped_role_membership import MicrosoftGraphScopedRoleMembership

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphScopedRoleMembership from a JSON string
microsoft_graph_scoped_role_membership_instance = MicrosoftGraphScopedRoleMembership.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphScopedRoleMembership.to_json())

# convert the object into a dict
microsoft_graph_scoped_role_membership_dict = microsoft_graph_scoped_role_membership_instance.to_dict()
# create an instance of MicrosoftGraphScopedRoleMembership from a dict
microsoft_graph_scoped_role_membership_from_dict = MicrosoftGraphScopedRoleMembership.from_dict(microsoft_graph_scoped_role_membership_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


