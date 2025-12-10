# MicrosoftGraphChannelSummary


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**guests_count** | **float** | Count of guests in a channel. | [optional] 
**has_members_from_other_tenants** | **bool** | Indicates whether external members are included on the channel. | [optional] 
**members_count** | **float** | Count of members in a channel. | [optional] 
**owners_count** | **float** | Count of owners in a channel. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_channel_summary import MicrosoftGraphChannelSummary

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphChannelSummary from a JSON string
microsoft_graph_channel_summary_instance = MicrosoftGraphChannelSummary.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphChannelSummary.to_json())

# convert the object into a dict
microsoft_graph_channel_summary_dict = microsoft_graph_channel_summary_instance.to_dict()
# create an instance of MicrosoftGraphChannelSummary from a dict
microsoft_graph_channel_summary_from_dict = MicrosoftGraphChannelSummary.from_dict(microsoft_graph_channel_summary_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


