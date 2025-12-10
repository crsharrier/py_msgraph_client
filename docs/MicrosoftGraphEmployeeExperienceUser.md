# MicrosoftGraphEmployeeExperienceUser


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**learning_course_activities** | [**List[MicrosoftGraphLearningCourseActivity]**](MicrosoftGraphLearningCourseActivity.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_employee_experience_user import MicrosoftGraphEmployeeExperienceUser

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphEmployeeExperienceUser from a JSON string
microsoft_graph_employee_experience_user_instance = MicrosoftGraphEmployeeExperienceUser.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphEmployeeExperienceUser.to_json())

# convert the object into a dict
microsoft_graph_employee_experience_user_dict = microsoft_graph_employee_experience_user_instance.to_dict()
# create an instance of MicrosoftGraphEmployeeExperienceUser from a dict
microsoft_graph_employee_experience_user_from_dict = MicrosoftGraphEmployeeExperienceUser.from_dict(microsoft_graph_employee_experience_user_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


