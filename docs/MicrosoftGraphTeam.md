# MicrosoftGraphTeam


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**classification** | **str** | An optional label. Typically describes the data or business sensitivity of the team. Must match one of a preconfigured set in the tenant&#39;s directory. | [optional] 
**created_date_time** | **datetime** | Timestamp at which the team was created. | [optional] 
**description** | **str** | An optional description for the team. Maximum length: 1,024 characters. | [optional] 
**display_name** | **str** | The name of the team. | [optional] 
**first_channel_name** | **str** | The name of the first channel in the team. This is an optional property, only used during team creation and isn&#39;t returned in methods to get and list teams. | [optional] 
**fun_settings** | [**MicrosoftGraphTeamFunSettings**](MicrosoftGraphTeamFunSettings.md) |  | [optional] 
**guest_settings** | [**MicrosoftGraphTeamGuestSettings**](MicrosoftGraphTeamGuestSettings.md) |  | [optional] 
**internal_id** | **str** | A unique ID for the team that was used in a few places such as the audit log/Office 365 Management Activity API. | [optional] 
**is_archived** | **bool** | Whether this team is in read-only mode. | [optional] 
**member_settings** | [**MicrosoftGraphTeamMemberSettings**](MicrosoftGraphTeamMemberSettings.md) |  | [optional] 
**messaging_settings** | [**MicrosoftGraphTeamMessagingSettings**](MicrosoftGraphTeamMessagingSettings.md) |  | [optional] 
**specialization** | [**MicrosoftGraphTeamSpecialization**](MicrosoftGraphTeamSpecialization.md) |  | [optional] 
**summary** | [**MicrosoftGraphTeamSummary**](MicrosoftGraphTeamSummary.md) |  | [optional] 
**tenant_id** | **str** | The ID of the Microsoft Entra tenant. | [optional] 
**visibility** | [**MicrosoftGraphTeamVisibilityType**](MicrosoftGraphTeamVisibilityType.md) |  | [optional] 
**web_url** | **str** | A hyperlink that goes to the team in the Microsoft Teams client. You get this URL when you right-click a team in the Microsoft Teams client and select Get link to team. This URL should be treated as an opaque blob, and not parsed. | [optional] 
**all_channels** | [**List[MicrosoftGraphChannel]**](MicrosoftGraphChannel.md) | List of channels either hosted in or shared with the team (incoming channels). | [optional] 
**channels** | [**List[MicrosoftGraphChannel]**](MicrosoftGraphChannel.md) | The collection of channels and messages associated with the team. | [optional] 
**group** | [**MicrosoftGraphGroup**](MicrosoftGraphGroup.md) |  | [optional] 
**incoming_channels** | [**List[MicrosoftGraphChannel]**](MicrosoftGraphChannel.md) | List of channels shared with the team. | [optional] 
**installed_apps** | [**List[MicrosoftGraphTeamsAppInstallation]**](MicrosoftGraphTeamsAppInstallation.md) | The apps installed in this team. | [optional] 
**members** | [**List[MicrosoftGraphConversationMember]**](MicrosoftGraphConversationMember.md) | Members and owners of the team. | [optional] 
**operations** | [**List[MicrosoftGraphTeamsAsyncOperation]**](MicrosoftGraphTeamsAsyncOperation.md) | The async operations that ran or are running on this team. | [optional] 
**permission_grants** | [**List[MicrosoftGraphResourceSpecificPermissionGrant]**](MicrosoftGraphResourceSpecificPermissionGrant.md) | A collection of permissions granted to apps to access the team. | [optional] 
**photo** | [**MicrosoftGraphProfilePhoto**](MicrosoftGraphProfilePhoto.md) |  | [optional] 
**primary_channel** | [**MicrosoftGraphChannel**](MicrosoftGraphChannel.md) |  | [optional] 
**schedule** | [**MicrosoftGraphSchedule**](MicrosoftGraphSchedule.md) |  | [optional] 
**tags** | [**List[MicrosoftGraphTeamworkTag]**](MicrosoftGraphTeamworkTag.md) | The tags associated with the team. | [optional] 
**template** | [**MicrosoftGraphTeamsTemplate**](MicrosoftGraphTeamsTemplate.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_team import MicrosoftGraphTeam

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphTeam from a JSON string
microsoft_graph_team_instance = MicrosoftGraphTeam.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphTeam.to_json())

# convert the object into a dict
microsoft_graph_team_dict = microsoft_graph_team_instance.to_dict()
# create an instance of MicrosoftGraphTeam from a dict
microsoft_graph_team_from_dict = MicrosoftGraphTeam.from_dict(microsoft_graph_team_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


