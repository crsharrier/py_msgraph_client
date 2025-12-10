# MicrosoftGraphChannelIdentity


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**channel_id** | **str** | The identity of the channel in which the message was posted. | [optional] 
**team_id** | **str** | The identity of the team in which the message was posted. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_channel_identity import MicrosoftGraphChannelIdentity

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphChannelIdentity from a JSON string
microsoft_graph_channel_identity_instance = MicrosoftGraphChannelIdentity.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphChannelIdentity.to_json())

# convert the object into a dict
microsoft_graph_channel_identity_dict = microsoft_graph_channel_identity_instance.to_dict()
# create an instance of MicrosoftGraphChannelIdentity from a dict
microsoft_graph_channel_identity_from_dict = MicrosoftGraphChannelIdentity.from_dict(microsoft_graph_channel_identity_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


