# MicrosoftGraphOnenotePage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The unique identifier for an entity. Read-only. | [optional] 
**var_self** | **str** | The endpoint where you can get details about the page. Read-only. | [optional] 
**created_date_time** | **datetime** | The date and time when the page was created. The timestamp represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z. Read-only. | [optional] 
**content** | **str** | The page&#39;s HTML content. | [optional] 
**content_url** | **str** | The URL for the page&#39;s HTML content.  Read-only. | [optional] 
**created_by_app_id** | **str** | The unique identifier of the application that created the page. Read-only. | [optional] 
**last_modified_date_time** | **datetime** | The date and time when the page was last modified. The timestamp represents date and time information using ISO 8601 format and is always in UTC time. For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z. Read-only. | [optional] 
**level** | **float** | The indentation level of the page. Read-only. | [optional] 
**links** | [**MicrosoftGraphPageLinks**](MicrosoftGraphPageLinks.md) |  | [optional] 
**order** | **float** | The order of the page within its parent section. Read-only. | [optional] 
**title** | **str** | The title of the page. | [optional] 
**user_tags** | **List[Optional[str]]** |  | [optional] 
**parent_notebook** | [**MicrosoftGraphNotebook**](MicrosoftGraphNotebook.md) |  | [optional] 
**parent_section** | [**MicrosoftGraphOnenoteSection**](MicrosoftGraphOnenoteSection.md) |  | [optional] 

## Example

```python
from msgraph_client.generated.models.microsoft_graph_onenote_page import MicrosoftGraphOnenotePage

# TODO update the JSON string below
json = "{}"
# create an instance of MicrosoftGraphOnenotePage from a JSON string
microsoft_graph_onenote_page_instance = MicrosoftGraphOnenotePage.from_json(json)
# print the JSON string representation of the object
print(MicrosoftGraphOnenotePage.to_json())

# convert the object into a dict
microsoft_graph_onenote_page_dict = microsoft_graph_onenote_page_instance.to_dict()
# create an instance of MicrosoftGraphOnenotePage from a dict
microsoft_graph_onenote_page_from_dict = MicrosoftGraphOnenotePage.from_dict(microsoft_graph_onenote_page_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


