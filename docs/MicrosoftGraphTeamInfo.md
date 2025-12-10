# MicrosoftGraphTeamInfo


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**display_name** | **str** | The name of the team. | [optional] 
**tenant_id** | **str** | The ID of the Microsoft Entra tenant. | [optional] 
**team** | [**MicrosoftGraphTeam**](MicrosoftGraphTeam.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_team_info import MicrosoftGraphTeamInfo

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphTeamInfo from a JSON string
microsoft_graph_team_info_instance = MicrosoftGraphTeamInfo.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphTeamInfo.to_json())

# convert the object into a dict
microsoft_graph_team_info_dict = microsoft_graph_team_info_instance.to_dict()
# create an instance of MicrosoftGraphTeamInfo from a dict
microsoft_graph_team_info_from_dict = MicrosoftGraphTeamInfo.from_dict(microsoft_graph_team_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


