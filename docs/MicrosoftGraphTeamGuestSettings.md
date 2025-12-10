# MicrosoftGraphTeamGuestSettings


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**allow_create_update_channels** | **bool** | If set to true, guests can add and update channels. | [optional] 
**allow_delete_channels** | **bool** | If set to true, guests can delete channels. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_team_guest_settings import MicrosoftGraphTeamGuestSettings

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphTeamGuestSettings from a JSON string
microsoft_graph_team_guest_settings_instance = MicrosoftGraphTeamGuestSettings.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphTeamGuestSettings.to_json())

# convert the object into a dict
microsoft_graph_team_guest_settings_dict = microsoft_graph_team_guest_settings_instance.to_dict()
# create an instance of MicrosoftGraphTeamGuestSettings from a dict
microsoft_graph_team_guest_settings_from_dict = MicrosoftGraphTeamGuestSettings.from_dict(microsoft_graph_team_guest_settings_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


