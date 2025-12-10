# MicrosoftGraphUserSolutionRoot


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**working_time_schedule** | [**MicrosoftGraphWorkingTimeSchedule**](MicrosoftGraphWorkingTimeSchedule.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_user_solution_root import MicrosoftGraphUserSolutionRoot

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphUserSolutionRoot from a JSON string
microsoft_graph_user_solution_root_instance = MicrosoftGraphUserSolutionRoot.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphUserSolutionRoot.to_json())

# convert the object into a dict
microsoft_graph_user_solution_root_dict = microsoft_graph_user_solution_root_instance.to_dict()
# create an instance of MicrosoftGraphUserSolutionRoot from a dict
microsoft_graph_user_solution_root_from_dict = MicrosoftGraphUserSolutionRoot.from_dict(microsoft_graph_user_solution_root_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


