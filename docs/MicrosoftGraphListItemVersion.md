# MicrosoftGraphListItemVersion


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**last_modified_by** | [**MicrosoftGraphIdentitySet**](MicrosoftGraphIdentitySet.md) |  | [optional] 
**last_modified_date_time** | **datetime** | Date and time the version was last modified. Read-only. | [optional] 
**publication** | [**MicrosoftGraphPublicationFacet**](MicrosoftGraphPublicationFacet.md) |  | [optional] 
**fields** | [**MicrosoftGraphFieldValueSet**](MicrosoftGraphFieldValueSet.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_list_item_version import MicrosoftGraphListItemVersion

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphListItemVersion from a JSON string
microsoft_graph_list_item_version_instance = MicrosoftGraphListItemVersion.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphListItemVersion.to_json())

# convert the object into a dict
microsoft_graph_list_item_version_dict = microsoft_graph_list_item_version_instance.to_dict()
# create an instance of MicrosoftGraphListItemVersion from a dict
microsoft_graph_list_item_version_from_dict = MicrosoftGraphListItemVersion.from_dict(microsoft_graph_list_item_version_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


