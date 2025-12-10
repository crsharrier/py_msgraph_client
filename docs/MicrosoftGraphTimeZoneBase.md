# MicrosoftGraphTimeZoneBase


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | The name of a time zone. It can be a standard time zone name such as &#39;Hawaii-Aleutian Standard Time&#39;, or &#39;Customized Time Zone&#39; for a custom time zone. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_time_zone_base import MicrosoftGraphTimeZoneBase

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphTimeZoneBase from a JSON string
microsoft_graph_time_zone_base_instance = MicrosoftGraphTimeZoneBase.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphTimeZoneBase.to_json())

# convert the object into a dict
microsoft_graph_time_zone_base_dict = microsoft_graph_time_zone_base_instance.to_dict()
# create an instance of MicrosoftGraphTimeZoneBase from a dict
microsoft_graph_time_zone_base_from_dict = MicrosoftGraphTimeZoneBase.from_dict(microsoft_graph_time_zone_base_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


