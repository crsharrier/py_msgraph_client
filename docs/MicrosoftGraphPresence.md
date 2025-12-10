# MicrosoftGraphPresence


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**activity** | **str** | The supplemental information to a user&#39;s availability. Possible values are available, away, beRightBack, busy, doNotDisturb, offline, outOfOffice, presenceUnknown. | [optional] 
**availability** | **str** | The base presence information for a user. Possible values are available, away, beRightBack, busy, doNotDisturb, focusing, inACall, inAMeeting, offline, presenting, presenceUnknown. | [optional] 
**out_of_office_settings** | [**MicrosoftGraphOutOfOfficeSettings**](MicrosoftGraphOutOfOfficeSettings.md) |  | [optional] 
**sequence_number** | **str** | The lexicographically sortable String stamp that represents the version of a presence object. | [optional] [readonly] 
**status_message** | [**MicrosoftGraphPresenceStatusMessage**](MicrosoftGraphPresenceStatusMessage.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_presence import MicrosoftGraphPresence

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphPresence from a JSON string
microsoft_graph_presence_instance = MicrosoftGraphPresence.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphPresence.to_json())

# convert the object into a dict
microsoft_graph_presence_dict = microsoft_graph_presence_instance.to_dict()
# create an instance of MicrosoftGraphPresence from a dict
microsoft_graph_presence_from_dict = MicrosoftGraphPresence.from_dict(microsoft_graph_presence_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


