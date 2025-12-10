# MicrosoftGraphAudio


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**album** | **str** | The title of the album for this audio file. | [optional] 
**album_artist** | **str** | The artist named on the album for the audio file. | [optional] 
**artist** | **str** | The performing artist for the audio file. | [optional] 
**bitrate** | **float** | Bitrate expressed in kbps. | [optional] 
**composers** | **str** | The name of the composer of the audio file. | [optional] 
**copyright** | **str** | Copyright information for the audio file. | [optional] 
**disc** | **float** | The number of the disc this audio file came from. | [optional] 
**disc_count** | **float** | The total number of discs in this album. | [optional] 
**duration** | **float** | Duration of the audio file, expressed in milliseconds | [optional] 
**genre** | **str** | The genre of this audio file. | [optional] 
**has_drm** | **bool** | Indicates if the file is protected with digital rights management. | [optional] 
**is_variable_bitrate** | **bool** | Indicates if the file is encoded with a variable bitrate. | [optional] 
**title** | **str** | The title of the audio file. | [optional] 
**track** | **float** | The number of the track on the original disc for this audio file. | [optional] 
**track_count** | **float** | The total number of tracks on the original disc for this audio file. | [optional] 
**year** | **float** | The year the audio file was recorded. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_audio import MicrosoftGraphAudio

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphAudio from a JSON string
microsoft_graph_audio_instance = MicrosoftGraphAudio.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphAudio.to_json())

# convert the object into a dict
microsoft_graph_audio_dict = microsoft_graph_audio_instance.to_dict()
# create an instance of MicrosoftGraphAudio from a dict
microsoft_graph_audio_from_dict = MicrosoftGraphAudio.from_dict(microsoft_graph_audio_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


