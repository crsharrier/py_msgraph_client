# MicrosoftGraphSharedWithChannelTeamInfo


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**display_name** | **str** | The name of the team. | [optional] 
**tenant_id** | **str** | The ID of the Microsoft Entra tenant. | [optional] 
**team** | [**MicrosoftGraphTeam**](MicrosoftGraphTeam.md) |  | [optional] 
**is_host_team** | **bool** | Indicates whether the team is the host of the channel. | [optional] 
**allowed_members** | [**List[MicrosoftGraphConversationMember]**](MicrosoftGraphConversationMember.md) | A collection of team members who have access to the shared channel. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_shared_with_channel_team_info import MicrosoftGraphSharedWithChannelTeamInfo

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphSharedWithChannelTeamInfo from a JSON string
microsoft_graph_shared_with_channel_team_info_instance = MicrosoftGraphSharedWithChannelTeamInfo.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphSharedWithChannelTeamInfo.to_json())

# convert the object into a dict
microsoft_graph_shared_with_channel_team_info_dict = microsoft_graph_shared_with_channel_team_info_instance.to_dict()
# create an instance of MicrosoftGraphSharedWithChannelTeamInfo from a dict
microsoft_graph_shared_with_channel_team_info_from_dict = MicrosoftGraphSharedWithChannelTeamInfo.from_dict(microsoft_graph_shared_with_channel_team_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


