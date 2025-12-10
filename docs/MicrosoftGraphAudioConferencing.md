# MicrosoftGraphAudioConferencing


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**conference_id** | **str** | The conference id of the online meeting. | [optional] 
**dialin_url** | **str** | A URL to the externally-accessible web page that contains dial-in information. | [optional] 
**toll_free_number** | **str** | The toll-free number that connects to the Audio Conference Provider. | [optional] 
**toll_free_numbers** | **List[Optional[str]]** | List of toll-free numbers that are displayed in the meeting invite. | [optional] 
**toll_number** | **str** | The toll number that connects to the Audio Conference Provider. | [optional] 
**toll_numbers** | **List[Optional[str]]** | List of toll numbers that are displayed in the meeting invite. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_audio_conferencing import MicrosoftGraphAudioConferencing

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphAudioConferencing from a JSON string
microsoft_graph_audio_conferencing_instance = MicrosoftGraphAudioConferencing.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphAudioConferencing.to_json())

# convert the object into a dict
microsoft_graph_audio_conferencing_dict = microsoft_graph_audio_conferencing_instance.to_dict()
# create an instance of MicrosoftGraphAudioConferencing from a dict
microsoft_graph_audio_conferencing_from_dict = MicrosoftGraphAudioConferencing.from_dict(microsoft_graph_audio_conferencing_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


