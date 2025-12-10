# MicrosoftGraphAssignedLabel


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**display_name** | **str** | The display name of the label. Read-only. | [optional] 
**label_id** | **str** | The unique identifier of the label. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_assigned_label import MicrosoftGraphAssignedLabel

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphAssignedLabel from a JSON string
microsoft_graph_assigned_label_instance = MicrosoftGraphAssignedLabel.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphAssignedLabel.to_json())

# convert the object into a dict
microsoft_graph_assigned_label_dict = microsoft_graph_assigned_label_instance.to_dict()
# create an instance of MicrosoftGraphAssignedLabel from a dict
microsoft_graph_assigned_label_from_dict = MicrosoftGraphAssignedLabel.from_dict(microsoft_graph_assigned_label_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


