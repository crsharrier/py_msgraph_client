# MicrosoftGraphPrintDocument


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**content_type** | **str** | The document&#39;s content (MIME) type. Read-only. | [optional] 
**display_name** | **str** | The document&#39;s name. Read-only. | [optional] 
**downloaded_date_time** | **datetime** | The time the document was downloaded. Read-only | [optional] 
**size** | **float** | The document&#39;s size in bytes. Read-only. | [optional] 
**uploaded_date_time** | **datetime** | The time the document was uploaded. Read-only | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_print_document import MicrosoftGraphPrintDocument

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphPrintDocument from a JSON string
microsoft_graph_print_document_instance = MicrosoftGraphPrintDocument.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphPrintDocument.to_json())

# convert the object into a dict
microsoft_graph_print_document_dict = microsoft_graph_print_document_instance.to_dict()
# create an instance of MicrosoftGraphPrintDocument from a dict
microsoft_graph_print_document_from_dict = MicrosoftGraphPrintDocument.from_dict(microsoft_graph_print_document_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


