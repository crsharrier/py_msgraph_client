# MicrosoftGraphTimeRange


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**end_time** | **str** | End time for the time range. | [optional] 
**start_time** | **str** | Start time for the time range. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_time_range import MicrosoftGraphTimeRange

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphTimeRange from a JSON string
microsoft_graph_time_range_instance = MicrosoftGraphTimeRange.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphTimeRange.to_json())

# convert the object into a dict
microsoft_graph_time_range_dict = microsoft_graph_time_range_instance.to_dict()
# create an instance of MicrosoftGraphTimeRange from a dict
microsoft_graph_time_range_from_dict = MicrosoftGraphTimeRange.from_dict(microsoft_graph_time_range_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


