# MicrosoftGraphOnlineMeetingInfo


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**conference_id** | **str** | The ID of the conference. | [optional] 
**join_url** | **str** | The external link that launches the online meeting. This is a URL that clients launch into a browser and will redirect the user to join the meeting. | [optional] 
**phones** | [**List[MicrosoftGraphPhone]**](MicrosoftGraphPhone.md) | All of the phone numbers associated with this conference. | [optional] 
**quick_dial** | **str** | The preformatted quick dial for this call. | [optional] 
**toll_free_numbers** | **List[Optional[str]]** | The toll free numbers that can be used to join the conference. | [optional] 
**toll_number** | **str** | The toll number that can be used to join the conference. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_online_meeting_info import MicrosoftGraphOnlineMeetingInfo

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphOnlineMeetingInfo from a JSON string
microsoft_graph_online_meeting_info_instance = MicrosoftGraphOnlineMeetingInfo.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphOnlineMeetingInfo.to_json())

# convert the object into a dict
microsoft_graph_online_meeting_info_dict = microsoft_graph_online_meeting_info_instance.to_dict()
# create an instance of MicrosoftGraphOnlineMeetingInfo from a dict
microsoft_graph_online_meeting_info_from_dict = MicrosoftGraphOnlineMeetingInfo.from_dict(microsoft_graph_online_meeting_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


