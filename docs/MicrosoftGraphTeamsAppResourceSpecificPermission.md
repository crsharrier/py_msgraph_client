# MicrosoftGraphTeamsAppResourceSpecificPermission


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**permission_type** | [**MicrosoftGraphTeamsAppResourceSpecificPermissionType**](MicrosoftGraphTeamsAppResourceSpecificPermissionType.md) |  | [optional] 
**permission_value** | **str** | The name of the resource-specific permission. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_teams_app_resource_specific_permission import MicrosoftGraphTeamsAppResourceSpecificPermission

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphTeamsAppResourceSpecificPermission from a JSON string
microsoft_graph_teams_app_resource_specific_permission_instance = MicrosoftGraphTeamsAppResourceSpecificPermission.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphTeamsAppResourceSpecificPermission.to_json())

# convert the object into a dict
microsoft_graph_teams_app_resource_specific_permission_dict = microsoft_graph_teams_app_resource_specific_permission_instance.to_dict()
# create an instance of MicrosoftGraphTeamsAppResourceSpecificPermission from a dict
microsoft_graph_teams_app_resource_specific_permission_from_dict = MicrosoftGraphTeamsAppResourceSpecificPermission.from_dict(microsoft_graph_teams_app_resource_specific_permission_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


