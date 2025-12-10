# MicrosoftGraphItemActionStat


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**action_count** | **float** | The number of times the action took place. Read-only. | [optional] 
**actor_count** | **float** | The number of distinct actors that performed the action. Read-only. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_item_action_stat import MicrosoftGraphItemActionStat

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphItemActionStat from a JSON string
microsoft_graph_item_action_stat_instance = MicrosoftGraphItemActionStat.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphItemActionStat.to_json())

# convert the object into a dict
microsoft_graph_item_action_stat_dict = microsoft_graph_item_action_stat_instance.to_dict()
# create an instance of MicrosoftGraphItemActionStat from a dict
microsoft_graph_item_action_stat_from_dict = MicrosoftGraphItemActionStat.from_dict(microsoft_graph_item_action_stat_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


