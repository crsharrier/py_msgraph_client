# MicrosoftGraphExtractSensitivityLabelsResult


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**labels** | [**List[MicrosoftGraphSensitivityLabelAssignment]**](MicrosoftGraphSensitivityLabelAssignment.md) | List of sensitivity labels assigned to a file. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_extract_sensitivity_labels_result import MicrosoftGraphExtractSensitivityLabelsResult

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphExtractSensitivityLabelsResult from a JSON string
microsoft_graph_extract_sensitivity_labels_result_instance = MicrosoftGraphExtractSensitivityLabelsResult.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphExtractSensitivityLabelsResult.to_json())

# convert the object into a dict
microsoft_graph_extract_sensitivity_labels_result_dict = microsoft_graph_extract_sensitivity_labels_result_instance.to_dict()
# create an instance of MicrosoftGraphExtractSensitivityLabelsResult from a dict
microsoft_graph_extract_sensitivity_labels_result_from_dict = MicrosoftGraphExtractSensitivityLabelsResult.from_dict(microsoft_graph_extract_sensitivity_labels_result_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


