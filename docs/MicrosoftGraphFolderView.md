# MicrosoftGraphFolderView


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**sort_by** | **str** | The method by which the folder should be sorted. | [optional] 
**sort_order** | **str** | If true, indicates that items should be sorted in descending order. Otherwise, items should be sorted ascending. | [optional] 
**view_type** | **str** | The type of view that should be used to represent the folder. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_folder_view import MicrosoftGraphFolderView

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphFolderView from a JSON string
microsoft_graph_folder_view_instance = MicrosoftGraphFolderView.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphFolderView.to_json())

# convert the object into a dict
microsoft_graph_folder_view_dict = microsoft_graph_folder_view_instance.to_dict()
# create an instance of MicrosoftGraphFolderView from a dict
microsoft_graph_folder_view_from_dict = MicrosoftGraphFolderView.from_dict(microsoft_graph_folder_view_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


