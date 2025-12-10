# MicrosoftGraphTeamsAppPermissionSet


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**resource_specific_permissions** | [**List[MicrosoftGraphTeamsAppResourceSpecificPermission]**](MicrosoftGraphTeamsAppResourceSpecificPermission.md) | A collection of resource-specific permissions. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_teams_app_permission_set import MicrosoftGraphTeamsAppPermissionSet

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphTeamsAppPermissionSet from a JSON string
microsoft_graph_teams_app_permission_set_instance = MicrosoftGraphTeamsAppPermissionSet.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphTeamsAppPermissionSet.to_json())

# convert the object into a dict
microsoft_graph_teams_app_permission_set_dict = microsoft_graph_teams_app_permission_set_instance.to_dict()
# create an instance of MicrosoftGraphTeamsAppPermissionSet from a dict
microsoft_graph_teams_app_permission_set_from_dict = MicrosoftGraphTeamsAppPermissionSet.from_dict(microsoft_graph_teams_app_permission_set_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


