# MicrosoftGraphManagedAppPolicy


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**created_date_time** | **datetime** | The date and time the policy was created. | [optional] 
**description** | **str** | The policy&#39;s description. | [optional] 
**display_name** | **str** | Policy display name. | [optional] 
**last_modified_date_time** | **datetime** | Last time the policy was modified. | [optional] 
**version** | **str** | Version of the entity. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_managed_app_policy import MicrosoftGraphManagedAppPolicy

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphManagedAppPolicy from a JSON string
microsoft_graph_managed_app_policy_instance = MicrosoftGraphManagedAppPolicy.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphManagedAppPolicy.to_json())

# convert the object into a dict
microsoft_graph_managed_app_policy_dict = microsoft_graph_managed_app_policy_instance.to_dict()
# create an instance of MicrosoftGraphManagedAppPolicy from a dict
microsoft_graph_managed_app_policy_from_dict = MicrosoftGraphManagedAppPolicy.from_dict(microsoft_graph_managed_app_policy_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


