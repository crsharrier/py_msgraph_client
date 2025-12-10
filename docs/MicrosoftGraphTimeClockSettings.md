# MicrosoftGraphTimeClockSettings


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**approved_location** | [**MicrosoftGraphGeoCoordinates**](MicrosoftGraphGeoCoordinates.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_time_clock_settings import MicrosoftGraphTimeClockSettings

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphTimeClockSettings from a JSON string
microsoft_graph_time_clock_settings_instance = MicrosoftGraphTimeClockSettings.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphTimeClockSettings.to_json())

# convert the object into a dict
microsoft_graph_time_clock_settings_dict = microsoft_graph_time_clock_settings_instance.to_dict()
# create an instance of MicrosoftGraphTimeClockSettings from a dict
microsoft_graph_time_clock_settings_from_dict = MicrosoftGraphTimeClockSettings.from_dict(microsoft_graph_time_clock_settings_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


