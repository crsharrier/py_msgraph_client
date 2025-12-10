# MicrosoftGraphAssociatedTeamInfo


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**display_name** | **str** | The name of the team. | [optional] 
**tenant_id** | **str** | The ID of the Microsoft Entra tenant. | [optional] 
**team** | [**MicrosoftGraphTeam**](MicrosoftGraphTeam.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_associated_team_info import MicrosoftGraphAssociatedTeamInfo

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphAssociatedTeamInfo from a JSON string
microsoft_graph_associated_team_info_instance = MicrosoftGraphAssociatedTeamInfo.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphAssociatedTeamInfo.to_json())

# convert the object into a dict
microsoft_graph_associated_team_info_dict = microsoft_graph_associated_team_info_instance.to_dict()
# create an instance of MicrosoftGraphAssociatedTeamInfo from a dict
microsoft_graph_associated_team_info_from_dict = MicrosoftGraphAssociatedTeamInfo.from_dict(microsoft_graph_associated_team_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


