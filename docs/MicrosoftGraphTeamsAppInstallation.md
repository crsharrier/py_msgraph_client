# MicrosoftGraphTeamsAppInstallation


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**consented_permission_set** | [**MicrosoftGraphTeamsAppPermissionSet**](MicrosoftGraphTeamsAppPermissionSet.md) |  | [optional] 
**teams_app** | [**MicrosoftGraphTeamsApp**](MicrosoftGraphTeamsApp.md) |  | [optional] 
**teams_app_definition** | [**MicrosoftGraphTeamsAppDefinition**](MicrosoftGraphTeamsAppDefinition.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_teams_app_installation import MicrosoftGraphTeamsAppInstallation

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphTeamsAppInstallation from a JSON string
microsoft_graph_teams_app_installation_instance = MicrosoftGraphTeamsAppInstallation.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphTeamsAppInstallation.to_json())

# convert the object into a dict
microsoft_graph_teams_app_installation_dict = microsoft_graph_teams_app_installation_instance.to_dict()
# create an instance of MicrosoftGraphTeamsAppInstallation from a dict
microsoft_graph_teams_app_installation_from_dict = MicrosoftGraphTeamsAppInstallation.from_dict(microsoft_graph_teams_app_installation_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


