# MicrosoftGraphTeamMessagingSettings


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**allow_channel_mentions** | **bool** | If set to true, @channel mentions are allowed. | [optional] 
**allow_owner_delete_messages** | **bool** | If set to true, owners can delete any message. | [optional] 
**allow_team_mentions** | **bool** | If set to true, @team mentions are allowed. | [optional] 
**allow_user_delete_messages** | **bool** | If set to true, users can delete their messages. | [optional] 
**allow_user_edit_messages** | **bool** | If set to true, users can edit their messages. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_team_messaging_settings import MicrosoftGraphTeamMessagingSettings

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphTeamMessagingSettings from a JSON string
microsoft_graph_team_messaging_settings_instance = MicrosoftGraphTeamMessagingSettings.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphTeamMessagingSettings.to_json())

# convert the object into a dict
microsoft_graph_team_messaging_settings_dict = microsoft_graph_team_messaging_settings_instance.to_dict()
# create an instance of MicrosoftGraphTeamMessagingSettings from a dict
microsoft_graph_team_messaging_settings_from_dict = MicrosoftGraphTeamMessagingSettings.from_dict(microsoft_graph_team_messaging_settings_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


