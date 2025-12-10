# MicrosoftGraphFile


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**hashes** | [**MicrosoftGraphHashes**](MicrosoftGraphHashes.md) |  | [optional] 
**mime_type** | **str** | The MIME type for the file. This is determined by logic on the server and might not be the value provided when the file was uploaded. Read-only. | [optional] 
**processing_metadata** | **bool** |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_file import MicrosoftGraphFile

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphFile from a JSON string
microsoft_graph_file_instance = MicrosoftGraphFile.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphFile.to_json())

# convert the object into a dict
microsoft_graph_file_dict = microsoft_graph_file_instance.to_dict()
# create an instance of MicrosoftGraphFile from a dict
microsoft_graph_file_from_dict = MicrosoftGraphFile.from_dict(microsoft_graph_file_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


