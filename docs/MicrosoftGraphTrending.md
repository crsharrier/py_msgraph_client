# MicrosoftGraphTrending


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**last_modified_date_time** | **datetime** | The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z | [optional] 
**resource_reference** | [**MicrosoftGraphResourceReference**](MicrosoftGraphResourceReference.md) |  | [optional] 
**resource_visualization** | [**MicrosoftGraphResourceVisualization**](MicrosoftGraphResourceVisualization.md) |  | [optional] 
**weight** | **float** | Value indicating how much the document is currently trending. The larger the number, the more the document is currently trending around the user (the more relevant it is). Returned documents are sorted by this value. | [optional] 
**resource** | [**MicrosoftGraphEntity**](MicrosoftGraphEntity.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_trending import MicrosoftGraphTrending

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphTrending from a JSON string
microsoft_graph_trending_instance = MicrosoftGraphTrending.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphTrending.to_json())

# convert the object into a dict
microsoft_graph_trending_dict = microsoft_graph_trending_instance.to_dict()
# create an instance of MicrosoftGraphTrending from a dict
microsoft_graph_trending_from_dict = MicrosoftGraphTrending.from_dict(microsoft_graph_trending_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


