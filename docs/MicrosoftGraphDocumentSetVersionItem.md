# MicrosoftGraphDocumentSetVersionItem


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**item_id** | **str** | The unique identifier for the item. | [optional] 
**title** | **str** | The title of the item. | [optional] 
**version_id** | **str** | The version ID of the item. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_document_set_version_item import MicrosoftGraphDocumentSetVersionItem

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphDocumentSetVersionItem from a JSON string
microsoft_graph_document_set_version_item_instance = MicrosoftGraphDocumentSetVersionItem.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphDocumentSetVersionItem.to_json())

# convert the object into a dict
microsoft_graph_document_set_version_item_dict = microsoft_graph_document_set_version_item_instance.to_dict()
# create an instance of MicrosoftGraphDocumentSetVersionItem from a dict
microsoft_graph_document_set_version_item_from_dict = MicrosoftGraphDocumentSetVersionItem.from_dict(microsoft_graph_document_set_version_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


