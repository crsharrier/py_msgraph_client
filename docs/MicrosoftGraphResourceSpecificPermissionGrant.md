# MicrosoftGraphResourceSpecificPermissionGrant


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**deleted_date_time** | **datetime** | Date and time when this object was deleted. Always null when the object hasn&#39;t been deleted. | [optional] 
**client_app_id** | **str** | ID of the service principal of the Microsoft Entra app that has been granted access. Read-only. | [optional] 
**client_id** | **str** | ID of the Microsoft Entra app that has been granted access. Read-only. | [optional] 
**permission** | **str** | The name of the resource-specific permission. Read-only. | [optional] 
**permission_type** | **str** | The type of permission. Possible values are: Application, Delegated. Read-only. | [optional] 
**resource_app_id** | **str** | ID of the Microsoft Entra app that is hosting the resource. Read-only. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_resource_specific_permission_grant import MicrosoftGraphResourceSpecificPermissionGrant

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphResourceSpecificPermissionGrant from a JSON string
microsoft_graph_resource_specific_permission_grant_instance = MicrosoftGraphResourceSpecificPermissionGrant.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphResourceSpecificPermissionGrant.to_json())

# convert the object into a dict
microsoft_graph_resource_specific_permission_grant_dict = microsoft_graph_resource_specific_permission_grant_instance.to_dict()
# create an instance of MicrosoftGraphResourceSpecificPermissionGrant from a dict
microsoft_graph_resource_specific_permission_grant_from_dict = MicrosoftGraphResourceSpecificPermissionGrant.from_dict(microsoft_graph_resource_specific_permission_grant_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


