# MicrosoftGraphLobbyBypassSettings


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**is_dial_in_bypass_enabled** | **bool** | Specifies whether or not to always let dial-in callers bypass the lobby. Optional. | [optional] 
**scope** | [**MicrosoftGraphLobbyBypassScope**](MicrosoftGraphLobbyBypassScope.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_lobby_bypass_settings import MicrosoftGraphLobbyBypassSettings

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphLobbyBypassSettings from a JSON string
microsoft_graph_lobby_bypass_settings_instance = MicrosoftGraphLobbyBypassSettings.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphLobbyBypassSettings.to_json())

# convert the object into a dict
microsoft_graph_lobby_bypass_settings_dict = microsoft_graph_lobby_bypass_settings_instance.to_dict()
# create an instance of MicrosoftGraphLobbyBypassSettings from a dict
microsoft_graph_lobby_bypass_settings_from_dict = MicrosoftGraphLobbyBypassSettings.from_dict(microsoft_graph_lobby_bypass_settings_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


