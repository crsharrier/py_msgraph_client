# MicrosoftGraphDateTimeTimeZone


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date_time** | **str** | A single point of time in a combined date and time representation ({date}T{time}; for example, 2017-08-29T04:00:00.0000000). | [optional] 
**time_zone** | **str** | Represents a time zone, for example, &#39;Pacific Standard Time&#39;. See below for more possible values. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_date_time_time_zone import MicrosoftGraphDateTimeTimeZone

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphDateTimeTimeZone from a JSON string
microsoft_graph_date_time_time_zone_instance = MicrosoftGraphDateTimeTimeZone.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphDateTimeTimeZone.to_json())

# convert the object into a dict
microsoft_graph_date_time_time_zone_dict = microsoft_graph_date_time_time_zone_instance.to_dict()
# create an instance of MicrosoftGraphDateTimeTimeZone from a dict
microsoft_graph_date_time_time_zone_from_dict = MicrosoftGraphDateTimeTimeZone.from_dict(microsoft_graph_date_time_time_zone_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


