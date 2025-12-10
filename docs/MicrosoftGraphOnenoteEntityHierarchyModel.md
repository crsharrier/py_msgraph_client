# MicrosoftGraphOnenoteEntityHierarchyModel


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**var_self** | **str** | The endpoint where you can get details about the page. Read-only. | [optional] 
**created_date_time** | **datetime** | The date and time when the page was created. The timestamp represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z. Read-only. | [optional] 
**created_by** | [**MicrosoftGraphIdentitySet**](MicrosoftGraphIdentitySet.md) |  | [optional] 
**display_name** | **str** | The name of the notebook. | [optional] 
**last_modified_by** | [**MicrosoftGraphIdentitySet**](MicrosoftGraphIdentitySet.md) |  | [optional] 
**last_modified_date_time** | **datetime** | The date and time when the notebook was last modified. The timestamp represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z. Read-only. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_onenote_entity_hierarchy_model import MicrosoftGraphOnenoteEntityHierarchyModel

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphOnenoteEntityHierarchyModel from a JSON string
microsoft_graph_onenote_entity_hierarchy_model_instance = MicrosoftGraphOnenoteEntityHierarchyModel.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphOnenoteEntityHierarchyModel.to_json())

# convert the object into a dict
microsoft_graph_onenote_entity_hierarchy_model_dict = microsoft_graph_onenote_entity_hierarchy_model_instance.to_dict()
# create an instance of MicrosoftGraphOnenoteEntityHierarchyModel from a dict
microsoft_graph_onenote_entity_hierarchy_model_from_dict = MicrosoftGraphOnenoteEntityHierarchyModel.from_dict(microsoft_graph_onenote_entity_hierarchy_model_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


