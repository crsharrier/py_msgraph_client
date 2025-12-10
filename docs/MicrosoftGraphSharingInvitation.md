# MicrosoftGraphSharingInvitation


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**email** | **str** | The email address provided for the recipient of the sharing invitation. Read-only. | [optional] 
**invited_by** | [**MicrosoftGraphIdentitySet**](MicrosoftGraphIdentitySet.md) |  | [optional] 
**redeemed_by** | **str** |  | [optional] 
**sign_in_required** | **bool** | If true the recipient of the invitation needs to sign in in order to access the shared item. Read-only. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_sharing_invitation import MicrosoftGraphSharingInvitation

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphSharingInvitation from a JSON string
microsoft_graph_sharing_invitation_instance = MicrosoftGraphSharingInvitation.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphSharingInvitation.to_json())

# convert the object into a dict
microsoft_graph_sharing_invitation_dict = microsoft_graph_sharing_invitation_instance.to_dict()
# create an instance of MicrosoftGraphSharingInvitation from a dict
microsoft_graph_sharing_invitation_from_dict = MicrosoftGraphSharingInvitation.from_dict(microsoft_graph_sharing_invitation_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


