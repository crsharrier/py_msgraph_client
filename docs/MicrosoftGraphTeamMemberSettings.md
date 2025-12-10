# MicrosoftGraphTeamMemberSettings


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**allow_add_remove_apps** | **bool** | If set to true, members can add and remove apps. | [optional] 
**allow_create_private_channels** | **bool** | If set to true, members can add and update private channels. | [optional] 
**allow_create_update_channels** | **bool** | If set to true, members can add and update channels. | [optional] 
**allow_create_update_remove_connectors** | **bool** | If set to true, members can add, update, and remove connectors. | [optional] 
**allow_create_update_remove_tabs** | **bool** | If set to true, members can add, update, and remove tabs. | [optional] 
**allow_delete_channels** | **bool** | If set to true, members can delete channels. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_team_member_settings import MicrosoftGraphTeamMemberSettings

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphTeamMemberSettings from a JSON string
microsoft_graph_team_member_settings_instance = MicrosoftGraphTeamMemberSettings.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphTeamMemberSettings.to_json())

# convert the object into a dict
microsoft_graph_team_member_settings_dict = microsoft_graph_team_member_settings_instance.to_dict()
# create an instance of MicrosoftGraphTeamMemberSettings from a dict
microsoft_graph_team_member_settings_from_dict = MicrosoftGraphTeamMemberSettings.from_dict(microsoft_graph_team_member_settings_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


