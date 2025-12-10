# MicrosoftGraphPublicationFacet


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**checked_out_by** | [**MicrosoftGraphIdentitySet**](MicrosoftGraphIdentitySet.md) |  | [optional] 
**level** | **str** | The state of publication for this document. Either published or checkout. Read-only. | [optional] 
**version_id** | **str** | The unique identifier for the version that is visible to the current caller. Read-only. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_publication_facet import MicrosoftGraphPublicationFacet

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphPublicationFacet from a JSON string
microsoft_graph_publication_facet_instance = MicrosoftGraphPublicationFacet.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphPublicationFacet.to_json())

# convert the object into a dict
microsoft_graph_publication_facet_dict = microsoft_graph_publication_facet_instance.to_dict()
# create an instance of MicrosoftGraphPublicationFacet from a dict
microsoft_graph_publication_facet_from_dict = MicrosoftGraphPublicationFacet.from_dict(microsoft_graph_publication_facet_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


