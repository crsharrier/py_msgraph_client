# MicrosoftGraphFolder


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**child_count** | **float** | Number of children contained immediately within this container. | [optional] 
**view** | [**MicrosoftGraphFolderView**](MicrosoftGraphFolderView.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_folder import MicrosoftGraphFolder

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphFolder from a JSON string
microsoft_graph_folder_instance = MicrosoftGraphFolder.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphFolder.to_json())

# convert the object into a dict
microsoft_graph_folder_dict = microsoft_graph_folder_instance.to_dict()
# create an instance of MicrosoftGraphFolder from a dict
microsoft_graph_folder_from_dict = MicrosoftGraphFolder.from_dict(microsoft_graph_folder_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


