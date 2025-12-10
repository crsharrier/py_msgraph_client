# MicrosoftGraphBaseItemVersion


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**last_modified_by** | [**MicrosoftGraphIdentitySet**](MicrosoftGraphIdentitySet.md) |  | [optional] 
**last_modified_date_time** | **datetime** | Date and time the version was last modified. Read-only. | [optional] 
**publication** | [**MicrosoftGraphPublicationFacet**](MicrosoftGraphPublicationFacet.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_base_item_version import MicrosoftGraphBaseItemVersion

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphBaseItemVersion from a JSON string
microsoft_graph_base_item_version_instance = MicrosoftGraphBaseItemVersion.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphBaseItemVersion.to_json())

# convert the object into a dict
microsoft_graph_base_item_version_dict = microsoft_graph_base_item_version_instance.to_dict()
# create an instance of MicrosoftGraphBaseItemVersion from a dict
microsoft_graph_base_item_version_from_dict = MicrosoftGraphBaseItemVersion.from_dict(microsoft_graph_base_item_version_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


