# MicrosoftGraphNotebook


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
**is_default** | **bool** | Indicates whether this is the user&#39;s default notebook. Read-only. | [optional] 
**is_shared** | **bool** | Indicates whether the notebook is shared. If true, the contents of the notebook can be seen by people other than the owner. Read-only. | [optional] 
**links** | [**MicrosoftGraphNotebookLinks**](MicrosoftGraphNotebookLinks.md) |  | [optional] 
**section_groups_url** | **str** | The URL for the sectionGroups navigation property, which returns all the section groups in the notebook. Read-only. | [optional] 
**sections_url** | **str** | The URL for the sections navigation property, which returns all the sections in the notebook. Read-only. | [optional] 
**user_role** | [**MicrosoftGraphOnenoteUserRole**](MicrosoftGraphOnenoteUserRole.md) |  | [optional] 
**section_groups** | [**List[MicrosoftGraphSectionGroup]**](MicrosoftGraphSectionGroup.md) | The section groups in the notebook. Read-only. Nullable. | [optional] 
**sections** | [**List[MicrosoftGraphOnenoteSection]**](MicrosoftGraphOnenoteSection.md) | The sections in the notebook. Read-only. Nullable. | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_notebook import MicrosoftGraphNotebook

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphNotebook from a JSON string
microsoft_graph_notebook_instance = MicrosoftGraphNotebook.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphNotebook.to_json())

# convert the object into a dict
microsoft_graph_notebook_dict = microsoft_graph_notebook_instance.to_dict()
# create an instance of MicrosoftGraphNotebook from a dict
microsoft_graph_notebook_from_dict = MicrosoftGraphNotebook.from_dict(microsoft_graph_notebook_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


