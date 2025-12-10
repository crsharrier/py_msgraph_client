# MicrosoftGraphTeamworkTagMember


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**display_name** | **str** | The member&#39;s display name. | [optional] 
**tenant_id** | **str** | The ID of the tenant that the tag member is a part of. | [optional] 
**user_id** | **str** | The user ID of the member. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_teamwork_tag_member import MicrosoftGraphTeamworkTagMember

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphTeamworkTagMember from a JSON string
microsoft_graph_teamwork_tag_member_instance = MicrosoftGraphTeamworkTagMember.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphTeamworkTagMember.to_json())

# convert the object into a dict
microsoft_graph_teamwork_tag_member_dict = microsoft_graph_teamwork_tag_member_instance.to_dict()
# create an instance of MicrosoftGraphTeamworkTagMember from a dict
microsoft_graph_teamwork_tag_member_from_dict = MicrosoftGraphTeamworkTagMember.from_dict(microsoft_graph_teamwork_tag_member_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


