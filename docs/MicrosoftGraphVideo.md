# MicrosoftGraphVideo


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**audio_bits_per_sample** | **float** | Number of audio bits per sample. | [optional] 
**audio_channels** | **float** | Number of audio channels. | [optional] 
**audio_format** | **str** | Name of the audio format (AAC, MP3, etc.). | [optional] 
**audio_samples_per_second** | **float** | Number of audio samples per second. | [optional] 
**bitrate** | **float** | Bit rate of the video in bits per second. | [optional] 
**duration** | **float** | Duration of the file in milliseconds. | [optional] 
**four_cc** | **str** | &#39;Four character code&#39; name of the video format. | [optional] 
**frame_rate** | **float** | Frame rate of the video. | [optional] 
**height** | **float** | Height of the video, in pixels. | [optional] 
**width** | **float** | Width of the video, in pixels. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_video import MicrosoftGraphVideo

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphVideo from a JSON string
microsoft_graph_video_instance = MicrosoftGraphVideo.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphVideo.to_json())

# convert the object into a dict
microsoft_graph_video_dict = microsoft_graph_video_instance.to_dict()
# create an instance of MicrosoftGraphVideo from a dict
microsoft_graph_video_from_dict = MicrosoftGraphVideo.from_dict(microsoft_graph_video_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


