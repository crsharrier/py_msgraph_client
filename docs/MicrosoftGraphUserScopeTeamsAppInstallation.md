# MicrosoftGraphUserScopeTeamsAppInstallation


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**consented_permission_set** | [**MicrosoftGraphTeamsAppPermissionSet**](MicrosoftGraphTeamsAppPermissionSet.md) |  | [optional] 
**teams_app** | [**MicrosoftGraphTeamsApp**](MicrosoftGraphTeamsApp.md) |  | [optional] 
**teams_app_definition** | [**MicrosoftGraphTeamsAppDefinition**](MicrosoftGraphTeamsAppDefinition.md) |  | [optional] 
**chat** | [**MicrosoftGraphChat**](MicrosoftGraphChat.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_user_scope_teams_app_installation import MicrosoftGraphUserScopeTeamsAppInstallation

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphUserScopeTeamsAppInstallation from a JSON string
microsoft_graph_user_scope_teams_app_installation_instance = MicrosoftGraphUserScopeTeamsAppInstallation.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphUserScopeTeamsAppInstallation.to_json())

# convert the object into a dict
microsoft_graph_user_scope_teams_app_installation_dict = microsoft_graph_user_scope_teams_app_installation_instance.to_dict()
# create an instance of MicrosoftGraphUserScopeTeamsAppInstallation from a dict
microsoft_graph_user_scope_teams_app_installation_from_dict = MicrosoftGraphUserScopeTeamsAppInstallation.from_dict(microsoft_graph_user_scope_teams_app_installation_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


