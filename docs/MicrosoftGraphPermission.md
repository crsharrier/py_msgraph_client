# MicrosoftGraphPermission


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**expiration_date_time** | **datetime** | A format of yyyy-MM-ddTHH:mm:ssZ of DateTimeOffset indicates the expiration time of the permission. DateTime.MinValue indicates there&#39;s no expiration set for this permission. Optional. | [optional] 
**granted_to** | [**MicrosoftGraphIdentitySet**](MicrosoftGraphIdentitySet.md) |  | [optional] 
**granted_to_identities** | [**List[MicrosoftGraphIdentitySet]**](MicrosoftGraphIdentitySet.md) | For type permissions, the details of the users to whom permission was granted. Read-only. | [optional] 
**granted_to_identities_v2** | [**List[MicrosoftGraphSharePointIdentitySet]**](MicrosoftGraphSharePointIdentitySet.md) | For link type permissions, the details of the users to whom permission was granted. Read-only. | [optional] 
**granted_to_v2** | [**MicrosoftGraphSharePointIdentitySet**](MicrosoftGraphSharePointIdentitySet.md) |  | [optional] 
**has_password** | **bool** | Indicates whether the password is set for this permission. This property only appears in the response. Optional. Read-only. For OneDrive Personal only.. | [optional] 
**inherited_from** | [**MicrosoftGraphItemReference**](MicrosoftGraphItemReference.md) |  | [optional] 
**invitation** | [**MicrosoftGraphSharingInvitation**](MicrosoftGraphSharingInvitation.md) |  | [optional] 
**link** | [**MicrosoftGraphSharingLink**](MicrosoftGraphSharingLink.md) |  | [optional] 
**roles** | **List[Optional[str]]** | The type of permission, for example, read. See below for the full list of roles. Read-only. | [optional] 
**share_id** | **str** | A unique token that can be used to access this shared item via the shares API. Read-only. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_permission import MicrosoftGraphPermission

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphPermission from a JSON string
microsoft_graph_permission_instance = MicrosoftGraphPermission.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphPermission.to_json())

# convert the object into a dict
microsoft_graph_permission_dict = microsoft_graph_permission_instance.to_dict()
# create an instance of MicrosoftGraphPermission from a dict
microsoft_graph_permission_from_dict = MicrosoftGraphPermission.from_dict(microsoft_graph_permission_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


