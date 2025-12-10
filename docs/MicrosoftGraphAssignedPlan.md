# MicrosoftGraphAssignedPlan


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**assigned_date_time** | **datetime** | The date and time at which the plan was assigned. The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z. | [optional] 
**capability_status** | **str** | Condition of the capability assignment. The possible values are Enabled, Warning, Suspended, Deleted, LockedOut. See a detailed description of each value. | [optional] 
**service** | **str** | The name of the service; for example, exchange. | [optional] 
**service_plan_id** | **str** | A GUID that identifies the service plan. For a complete list of GUIDs and their equivalent friendly service names, see Product names and service plan identifiers for licensing. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_assigned_plan import MicrosoftGraphAssignedPlan

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphAssignedPlan from a JSON string
microsoft_graph_assigned_plan_instance = MicrosoftGraphAssignedPlan.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphAssignedPlan.to_json())

# convert the object into a dict
microsoft_graph_assigned_plan_dict = microsoft_graph_assigned_plan_instance.to_dict()
# create an instance of MicrosoftGraphAssignedPlan from a dict
microsoft_graph_assigned_plan_from_dict = MicrosoftGraphAssignedPlan.from_dict(microsoft_graph_assigned_plan_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


