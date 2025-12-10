# MicrosoftGraphSensitivityLabel


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**action_source** | [**MicrosoftGraphLabelActionSource**](MicrosoftGraphLabelActionSource.md) |  | [optional] 
**auto_tooltip** | **str** |  | [optional] 
**description** | **str** |  | [optional] 
**display_name** | **str** |  | [optional] 
**is_default** | **bool** |  | [optional] 
**is_endpoint_protection_enabled** | **bool** |  | [optional] 
**is_scoped_to_user** | **bool** |  | [optional] 
**locale** | **str** |  | [optional] 
**name** | **str** |  | [optional] 
**priority** | **float** |  | [optional] 
**tool_tip** | **str** |  | [optional] 
**rights** | [**MicrosoftGraphUsageRightsIncluded**](MicrosoftGraphUsageRightsIncluded.md) |  | [optional] 
**sublabels** | [**List[MicrosoftGraphSensitivityLabel]**](MicrosoftGraphSensitivityLabel.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_sensitivity_label import MicrosoftGraphSensitivityLabel

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphSensitivityLabel from a JSON string
microsoft_graph_sensitivity_label_instance = MicrosoftGraphSensitivityLabel.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphSensitivityLabel.to_json())

# convert the object into a dict
microsoft_graph_sensitivity_label_dict = microsoft_graph_sensitivity_label_instance.to_dict()
# create an instance of MicrosoftGraphSensitivityLabel from a dict
microsoft_graph_sensitivity_label_from_dict = MicrosoftGraphSensitivityLabel.from_dict(microsoft_graph_sensitivity_label_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


