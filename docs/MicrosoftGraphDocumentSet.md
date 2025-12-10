# MicrosoftGraphDocumentSet


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**allowed_content_types** | [**List[MicrosoftGraphContentTypeInfo]**](MicrosoftGraphContentTypeInfo.md) | Content types allowed in document set. | [optional] 
**default_contents** | [**List[MicrosoftGraphDocumentSetContent]**](MicrosoftGraphDocumentSetContent.md) | Default contents of document set. | [optional] 
**propagate_welcome_page_changes** | **bool** | Specifies whether to push welcome page changes to inherited content types. | [optional] 
**should_prefix_name_to_file** | **bool** | Indicates whether to add the name of the document set to each file name. | [optional] 
**welcome_page_url** | **str** | Welcome page absolute URL. | [optional] 
**shared_columns** | [**List[MicrosoftGraphColumnDefinition]**](MicrosoftGraphColumnDefinition.md) |  | [optional] 
**welcome_page_columns** | [**List[MicrosoftGraphColumnDefinition]**](MicrosoftGraphColumnDefinition.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_document_set import MicrosoftGraphDocumentSet

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphDocumentSet from a JSON string
microsoft_graph_document_set_instance = MicrosoftGraphDocumentSet.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphDocumentSet.to_json())

# convert the object into a dict
microsoft_graph_document_set_dict = microsoft_graph_document_set_instance.to_dict()
# create an instance of MicrosoftGraphDocumentSet from a dict
microsoft_graph_document_set_from_dict = MicrosoftGraphDocumentSet.from_dict(microsoft_graph_document_set_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


