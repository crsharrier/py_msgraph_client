# CollectionOfItemActivityStat


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**value** | [**List[MicrosoftGraphItemActivityStat]**](MicrosoftGraphItemActivityStat.md) |  | [optional] 
**odata_next_link** | **str** |  | [optional] 

## Example

```python
from msgraph_client.generated.models.collection_of_item_activity_stat import CollectionOfItemActivityStat

# TODO update the JSON string below
json = "{}"
# create an instance of CollectionOfItemActivityStat from a JSON string
collection_of_item_activity_stat_instance = CollectionOfItemActivityStat.from_json(json)
# print the JSON string representation of the object
print(CollectionOfItemActivityStat.to_json())

# convert the object into a dict
collection_of_item_activity_stat_dict = collection_of_item_activity_stat_instance.to_dict()
# create an instance of CollectionOfItemActivityStat from a dict
collection_of_item_activity_stat_from_dict = CollectionOfItemActivityStat.from_dict(collection_of_item_activity_stat_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


