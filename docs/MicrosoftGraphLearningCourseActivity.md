# MicrosoftGraphLearningCourseActivity


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**completed_date_time** | **datetime** | Date and time when the assignment was completed. Optional. | [optional] 
**completion_percentage** | **float** | The percentage completion value of the course activity. Optional. | [optional] 
**externalcourse_activity_id** | **str** |  | [optional] 
**learner_user_id** | **str** | The user ID of the learner to whom the activity is assigned. Required. | [optional] 
**learning_content_id** | **str** | The ID of the learning content created in Viva Learning. Required. | [optional] 
**learning_provider_id** | **str** | The registration ID of the provider. Required. | [optional] 
**status** | [**MicrosoftGraphCourseStatus**](MicrosoftGraphCourseStatus.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_learning_course_activity import MicrosoftGraphLearningCourseActivity

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphLearningCourseActivity from a JSON string
microsoft_graph_learning_course_activity_instance = MicrosoftGraphLearningCourseActivity.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphLearningCourseActivity.to_json())

# convert the object into a dict
microsoft_graph_learning_course_activity_dict = microsoft_graph_learning_course_activity_instance.to_dict()
# create an instance of MicrosoftGraphLearningCourseActivity from a dict
microsoft_graph_learning_course_activity_from_dict = MicrosoftGraphLearningCourseActivity.from_dict(microsoft_graph_learning_course_activity_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


