# DriveItemAssignSensitivityLabelRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**sensitivity_label_id** | **str** |  | [optional] 
**assignment_method** | [**MicrosoftGraphSensitivityLabelAssignmentMethod**](MicrosoftGraphSensitivityLabelAssignmentMethod.md) |  | [optional] 
**justification_text** | **str** |  | [optional] 

## Example

```python
from msgraph_client.generated.models.drive_item_assign_sensitivity_label_request import DriveItemAssignSensitivityLabelRequest

# TODO update the JSON string below
json = "{}"
# create an instance of DriveItemAssignSensitivityLabelRequest from a JSON string
drive_item_assign_sensitivity_label_request_instance = DriveItemAssignSensitivityLabelRequest.from_json(json)
# print the JSON string representation of the object
print(DriveItemAssignSensitivityLabelRequest.to_json())

# convert the object into a dict
drive_item_assign_sensitivity_label_request_dict = drive_item_assign_sensitivity_label_request_instance.to_dict()
# create an instance of DriveItemAssignSensitivityLabelRequest from a dict
drive_item_assign_sensitivity_label_request_from_dict = DriveItemAssignSensitivityLabelRequest.from_dict(drive_item_assign_sensitivity_label_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


