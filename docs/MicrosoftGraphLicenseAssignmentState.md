# MicrosoftGraphLicenseAssignmentState


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**assigned_by_group** | **str** |  | [optional] 
**disabled_plans** | **List[Optional[str]]** |  | [optional] 
**error** | **str** |  | [optional] 
**last_updated_date_time** | **datetime** |  | [optional] 
**sku_id** | **str** |  | [optional] 
**state** | **str** |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_license_assignment_state import MicrosoftGraphLicenseAssignmentState

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphLicenseAssignmentState from a JSON string
microsoft_graph_license_assignment_state_instance = MicrosoftGraphLicenseAssignmentState.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphLicenseAssignmentState.to_json())

# convert the object into a dict
microsoft_graph_license_assignment_state_dict = microsoft_graph_license_assignment_state_instance.to_dict()
# create an instance of MicrosoftGraphLicenseAssignmentState from a dict
microsoft_graph_license_assignment_state_from_dict = MicrosoftGraphLicenseAssignmentState.from_dict(microsoft_graph_license_assignment_state_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


