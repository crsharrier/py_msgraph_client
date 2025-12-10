# MicrosoftGraphDocumentSetVersion


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**last_modified_by** | [**MicrosoftGraphIdentitySet**](MicrosoftGraphIdentitySet.md) |  | [optional] 
**last_modified_date_time** | **datetime** | Date and time the version was last modified. Read-only. | [optional] 
**publication** | [**MicrosoftGraphPublicationFacet**](MicrosoftGraphPublicationFacet.md) |  | [optional] 
**fields** | [**MicrosoftGraphFieldValueSet**](MicrosoftGraphFieldValueSet.md) |  | [optional] 
**comment** | **str** | Comment about the captured version. | [optional] 
**created_by** | [**MicrosoftGraphIdentitySet**](MicrosoftGraphIdentitySet.md) |  | [optional] 
**created_date_time** | **datetime** | Date and time when this version was created. | [optional] 
**items** | [**List[MicrosoftGraphDocumentSetVersionItem]**](MicrosoftGraphDocumentSetVersionItem.md) | Items within the document set that are captured as part of this version. | [optional] 
**should_capture_minor_version** | **bool** | If true, minor versions of items are also captured; otherwise, only major versions are captured. The default value is false. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_document_set_version import MicrosoftGraphDocumentSetVersion

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphDocumentSetVersion from a JSON string
microsoft_graph_document_set_version_instance = MicrosoftGraphDocumentSetVersion.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphDocumentSetVersion.to_json())

# convert the object into a dict
microsoft_graph_document_set_version_dict = microsoft_graph_document_set_version_instance.to_dict()
# create an instance of MicrosoftGraphDocumentSetVersion from a dict
microsoft_graph_document_set_version_from_dict = MicrosoftGraphDocumentSetVersion.from_dict(microsoft_graph_document_set_version_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


