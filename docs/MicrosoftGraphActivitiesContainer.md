# MicrosoftGraphActivitiesContainer


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**content_activities** | [**List[MicrosoftGraphContentActivity]**](MicrosoftGraphContentActivity.md) | Collection of activity logs related to content processing. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_activities_container import MicrosoftGraphActivitiesContainer

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphActivitiesContainer from a JSON string
microsoft_graph_activities_container_instance = MicrosoftGraphActivitiesContainer.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphActivitiesContainer.to_json())

# convert the object into a dict
microsoft_graph_activities_container_dict = microsoft_graph_activities_container_instance.to_dict()
# create an instance of MicrosoftGraphActivitiesContainer from a dict
microsoft_graph_activities_container_from_dict = MicrosoftGraphActivitiesContainer.from_dict(microsoft_graph_activities_container_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


