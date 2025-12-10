# MicrosoftGraphItemActivityStat


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**access** | [**MicrosoftGraphItemActionStat**](MicrosoftGraphItemActionStat.md) |  | [optional] 
**create** | [**MicrosoftGraphItemActionStat**](MicrosoftGraphItemActionStat.md) |  | [optional] 
**delete** | [**MicrosoftGraphItemActionStat**](MicrosoftGraphItemActionStat.md) |  | [optional] 
**edit** | [**MicrosoftGraphItemActionStat**](MicrosoftGraphItemActionStat.md) |  | [optional] 
**end_date_time** | **datetime** | When the interval ends. Read-only. | [optional] 
**incomplete_data** | [**MicrosoftGraphIncompleteData**](MicrosoftGraphIncompleteData.md) |  | [optional] 
**is_trending** | **bool** | Indicates whether the item is &#39;trending.&#39; Read-only. | [optional] 
**move** | [**MicrosoftGraphItemActionStat**](MicrosoftGraphItemActionStat.md) |  | [optional] 
**start_date_time** | **datetime** | When the interval starts. Read-only. | [optional] 
**activities** | [**List[MicrosoftGraphItemActivity]**](MicrosoftGraphItemActivity.md) | Exposes the itemActivities represented in this itemActivityStat resource. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_item_activity_stat import MicrosoftGraphItemActivityStat

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphItemActivityStat from a JSON string
microsoft_graph_item_activity_stat_instance = MicrosoftGraphItemActivityStat.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphItemActivityStat.to_json())

# convert the object into a dict
microsoft_graph_item_activity_stat_dict = microsoft_graph_item_activity_stat_instance.to_dict()
# create an instance of MicrosoftGraphItemActivityStat from a dict
microsoft_graph_item_activity_stat_from_dict = MicrosoftGraphItemActivityStat.from_dict(microsoft_graph_item_activity_stat_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


