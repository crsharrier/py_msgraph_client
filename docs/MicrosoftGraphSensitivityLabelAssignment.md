# MicrosoftGraphSensitivityLabelAssignment


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**assignment_method** | [**MicrosoftGraphSensitivityLabelAssignmentMethod**](MicrosoftGraphSensitivityLabelAssignmentMethod.md) |  | [optional] 
**sensitivity_label_id** | **str** | The unique identifier for the sensitivity label assigned to the file. | [optional] 
**tenant_id** | **str** | The unique identifier for the tenant that hosts the file when this label is applied. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_sensitivity_label_assignment import MicrosoftGraphSensitivityLabelAssignment

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphSensitivityLabelAssignment from a JSON string
microsoft_graph_sensitivity_label_assignment_instance = MicrosoftGraphSensitivityLabelAssignment.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphSensitivityLabelAssignment.to_json())

# convert the object into a dict
microsoft_graph_sensitivity_label_assignment_dict = microsoft_graph_sensitivity_label_assignment_instance.to_dict()
# create an instance of MicrosoftGraphSensitivityLabelAssignment from a dict
microsoft_graph_sensitivity_label_assignment_from_dict = MicrosoftGraphSensitivityLabelAssignment.from_dict(microsoft_graph_sensitivity_label_assignment_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


