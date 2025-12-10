# MicrosoftGraphGroupLifecyclePolicy


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**alternate_notification_emails** | **str** | List of email address to send notifications for groups without owners. Multiple email address can be defined by separating email address with a semicolon. | [optional] 
**group_lifetime_in_days** | **float** | Number of days before a group expires and needs to be renewed. Once renewed, the group expiration is extended by the number of days defined. | [optional] 
**managed_group_types** | **str** | The group type for which the expiration policy applies. Possible values are All, Selected or None. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_group_lifecycle_policy import MicrosoftGraphGroupLifecyclePolicy

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphGroupLifecyclePolicy from a JSON string
microsoft_graph_group_lifecycle_policy_instance = MicrosoftGraphGroupLifecyclePolicy.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphGroupLifecyclePolicy.to_json())

# convert the object into a dict
microsoft_graph_group_lifecycle_policy_dict = microsoft_graph_group_lifecycle_policy_instance.to_dict()
# create an instance of MicrosoftGraphGroupLifecyclePolicy from a dict
microsoft_graph_group_lifecycle_policy_from_dict = MicrosoftGraphGroupLifecyclePolicy.from_dict(microsoft_graph_group_lifecycle_policy_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


