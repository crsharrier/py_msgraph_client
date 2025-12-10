# MicrosoftGraphAppRoleAssignment


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**deleted_date_time** | **datetime** | Date and time when this object was deleted. Always null when the object hasn&#39;t been deleted. | [optional] 
**app_role_id** | **str** | The identifier (id) for the app role that&#39;s assigned to the principal. This app role must be exposed in the appRoles property on the resource application&#39;s service principal (resourceId). If the resource application hasn&#39;t declared any app roles, a default app role ID of 00000000-0000-0000-0000-000000000000 can be specified to signal that the principal is assigned to the resource app without any specific app roles. Required on create. | [optional] 
**created_date_time** | **datetime** | The time when the app role assignment was created. The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z. Read-only. | [optional] 
**principal_display_name** | **str** | The display name of the user, group, or service principal that was granted the app role assignment. Maximum length is 256 characters. Read-only. Supports $filter (eq and startswith). | [optional] 
**principal_id** | **str** | The unique identifier (id) for the user, security group, or service principal being granted the app role. Security groups with dynamic memberships are supported. Required on create. | [optional] 
**principal_type** | **str** | The type of the assigned principal. This can either be User, Group, or ServicePrincipal. Read-only. | [optional] 
**resource_display_name** | **str** | The display name of the resource app&#39;s service principal to which the assignment is made. Maximum length is 256 characters. | [optional] 
**resource_id** | **str** | The unique identifier (id) for the resource service principal for which the assignment is made. Required on create. Supports $filter (eq only). | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_app_role_assignment import MicrosoftGraphAppRoleAssignment

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphAppRoleAssignment from a JSON string
microsoft_graph_app_role_assignment_instance = MicrosoftGraphAppRoleAssignment.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphAppRoleAssignment.to_json())

# convert the object into a dict
microsoft_graph_app_role_assignment_dict = microsoft_graph_app_role_assignment_instance.to_dict()
# create an instance of MicrosoftGraphAppRoleAssignment from a dict
microsoft_graph_app_role_assignment_from_dict = MicrosoftGraphAppRoleAssignment.from_dict(microsoft_graph_app_role_assignment_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


