# MicrosoftGraphDocumentSetContent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**content_type** | [**MicrosoftGraphContentTypeInfo**](MicrosoftGraphContentTypeInfo.md) |  | [optional] 
**file_name** | **str** | Name of the file in resource folder that should be added as a default content or a template in the document set. | [optional] 
**folder_name** | **str** | Folder name in which the file will be placed when a new document set is created in the library. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_document_set_content import MicrosoftGraphDocumentSetContent

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphDocumentSetContent from a JSON string
microsoft_graph_document_set_content_instance = MicrosoftGraphDocumentSetContent.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphDocumentSetContent.to_json())

# convert the object into a dict
microsoft_graph_document_set_content_dict = microsoft_graph_document_set_content_instance.to_dict()
# create an instance of MicrosoftGraphDocumentSetContent from a dict
microsoft_graph_document_set_content_from_dict = MicrosoftGraphDocumentSetContent.from_dict(microsoft_graph_document_set_content_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


