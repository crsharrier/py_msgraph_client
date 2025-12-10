# MicrosoftGraphTeamsAppAuthorization


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**client_app_id** | **str** | The registration ID of the Microsoft Entra app ID associated with the teamsApp. | [optional] 
**required_permission_set** | [**MicrosoftGraphTeamsAppPermissionSet**](MicrosoftGraphTeamsAppPermissionSet.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_teams_app_authorization import MicrosoftGraphTeamsAppAuthorization

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphTeamsAppAuthorization from a JSON string
microsoft_graph_teams_app_authorization_instance = MicrosoftGraphTeamsAppAuthorization.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphTeamsAppAuthorization.to_json())

# convert the object into a dict
microsoft_graph_teams_app_authorization_dict = microsoft_graph_teams_app_authorization_instance.to_dict()
# create an instance of MicrosoftGraphTeamsAppAuthorization from a dict
microsoft_graph_teams_app_authorization_from_dict = MicrosoftGraphTeamsAppAuthorization.from_dict(microsoft_graph_teams_app_authorization_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


