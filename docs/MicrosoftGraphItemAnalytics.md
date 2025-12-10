# MicrosoftGraphItemAnalytics


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**all_time** | [**MicrosoftGraphItemActivityStat**](MicrosoftGraphItemActivityStat.md) |  | [optional] 
**item_activity_stats** | [**List[MicrosoftGraphItemActivityStat]**](MicrosoftGraphItemActivityStat.md) |  | [optional] 
**last_seven_days** | [**MicrosoftGraphItemActivityStat**](MicrosoftGraphItemActivityStat.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_item_analytics import MicrosoftGraphItemAnalytics

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphItemAnalytics from a JSON string
microsoft_graph_item_analytics_instance = MicrosoftGraphItemAnalytics.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphItemAnalytics.to_json())

# convert the object into a dict
microsoft_graph_item_analytics_dict = microsoft_graph_item_analytics_instance.to_dict()
# create an instance of MicrosoftGraphItemAnalytics from a dict
microsoft_graph_item_analytics_from_dict = MicrosoftGraphItemAnalytics.from_dict(microsoft_graph_item_analytics_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


