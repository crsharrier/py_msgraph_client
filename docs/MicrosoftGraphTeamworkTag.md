# MicrosoftGraphTeamworkTag


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**description** | **str** | The description of the tag as it appears to the user in Microsoft Teams. A teamworkTag can&#39;t have more than 200 teamworkTagMembers. | [optional] 
**display_name** | **str** | The name of the tag as it appears to the user in Microsoft Teams. | [optional] 
**member_count** | **float** | The number of users assigned to the tag. | [optional] 
**tag_type** | [**MicrosoftGraphTeamworkTagType**](MicrosoftGraphTeamworkTagType.md) |  | [optional] 
**team_id** | **str** | ID of the team in which the tag is defined. | [optional] 
**members** | [**List[MicrosoftGraphTeamworkTagMember]**](MicrosoftGraphTeamworkTagMember.md) | Users assigned to the tag. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_teamwork_tag import MicrosoftGraphTeamworkTag

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphTeamworkTag from a JSON string
microsoft_graph_teamwork_tag_instance = MicrosoftGraphTeamworkTag.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphTeamworkTag.to_json())

# convert the object into a dict
microsoft_graph_teamwork_tag_dict = microsoft_graph_teamwork_tag_instance.to_dict()
# create an instance of MicrosoftGraphTeamworkTag from a dict
microsoft_graph_teamwork_tag_from_dict = MicrosoftGraphTeamworkTag.from_dict(microsoft_graph_teamwork_tag_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


